# Epic F1-E6: Vector Embeddings Integration

## Document Metadata
```yaml
document_type: epic
epic_id: F1-E6
parent_feature: F1
version: 1.0
created_date: 2025-10-01
status: ready_for_user_stories
owner: product_owner
story_points: 5
priority: P1
sprint: Sprint 4
```

## Epic Overview

**Name:** Vector Embeddings Integration
**Feature:** F1 - Database & Vector Store Setup
**Story Points:** 5
**Priority:** P1 (High)
**Dependencies:** F1-E2 (Database Schema), F1-E4 (ORM Models)

## Parent Context

**Feature:** Database & Vector Store Setup
**Vision:** AI-Powered Hierarchical Document Management System

This epic implements the embedding generation and storage pipeline using OpenAI's text-embedding-3-small model and pgvector for storage. Documents are chunked into 500-token segments, embedded, and stored in the document_embeddings table for RAG-powered context retrieval.

## Business Value

- **Semantic Search:** Find relevant documents by meaning, not just keywords
- **Context-Aware AI:** Inject relevant parent/related document chunks into prompts
- **Scalability:** pgvector handles millions of embeddings efficiently
- **Cost Optimization:** Only embed changed content (incremental updates)
- **Quality:** Better AI responses with relevant context

## Detailed Acceptance Criteria

### AC1: OpenAI Embedding Integration
- [ ] OpenAI API client configured with text-embedding-3-small model
- [ ] Environment variable: OPENAI_EMBEDDING_MODEL (default: text-embedding-3-small)
- [ ] Embedding dimension: 1536 (configured in database)
- [ ] Batch embedding support (process up to 100 chunks at once)
- [ ] Error handling for API failures with retry logic
- [ ] Token usage tracking and logging

### AC2: Document Chunking Strategy
- [ ] Split documents into chunks of ~500 tokens each
- [ ] Use LangChain's RecursiveCharacterTextSplitter
- [ ] Chunk overlap: 50 tokens (for context continuity)
- [ ] Preserve markdown structure (don't split mid-sentence)
- [ ] Store chunk metadata: chunk_index, chunk_size, section_title
- [ ] Handle edge cases: documents < 500 tokens (single chunk)

### AC3: Embedding Generation Service
- [ ] `generate_embeddings(document_id)` creates embeddings for document
- [ ] Retrieve document content_markdown
- [ ] Chunk content using chunking strategy
- [ ] Generate embeddings via OpenAI API (batched)
- [ ] Store in document_embeddings table
- [ ] Update document metadata: {embeddings_generated: true, embedding_count: N}
- [ ] Idempotent: Skip if embeddings already exist and content unchanged

### AC4: Incremental Embedding Updates
- [ ] Detect document content changes (compare content hash)
- [ ] Delete old embeddings for changed documents
- [ ] Regenerate embeddings only for changed content
- [ ] Store content hash in document metadata: {content_hash: "..."}
- [ ] Background job to update stale embeddings

### AC5: Vector Similarity Search
- [ ] `search_similar(query_text, top_k, filters)` method
- [ ] Generate embedding for query text
- [ ] Use pgvector cosine similarity: `embedding <=> query_embedding`
- [ ] Return top K most similar chunks with metadata
- [ ] Support filters: document_type, user_id, date_range
- [ ] Performance: < 500ms for search across 100K embeddings

### AC6: Parent Context Retrieval for RAG
- [ ] `get_relevant_context(document_id, max_chunks)` method
- [ ] Get all ancestor document IDs
- [ ] Search embeddings from ancestor documents
- [ ] Use current document's content as query
- [ ] Return top N most relevant chunks from ancestors
- [ ] Format as context string for prompt injection

### AC7: Embedding Storage Optimization
- [ ] Index on embedding column: CREATE INDEX USING ivfflat
- [ ] Partition document_embeddings by document_id if > 1M rows
- [ ] Compression for chunk_text (use PostgreSQL TOAST)
- [ ] Archive old embeddings (documents marked 'stale')

### AC8: Embedding Quality Metrics
- [ ] Log embedding generation time per document
- [ ] Track API costs per embedding batch
- [ ] Monitor embedding storage size
- [ ] Calculate average similarity scores
- [ ] Alert if embedding generation fails repeatedly

## User Stories

1. **US-F1-E6-S1: OpenAI Embedding Service** (2 points)
   - Implement OpenAI API client for embedding generation

2. **US-F1-E6-S2: Document Chunking & Storage** (2 points)
   - Implement chunking strategy and embedding storage pipeline

3. **US-F1-E6-S3: Vector Similarity Search** (1 point)
   - Implement pgvector similarity search with filters

## Technical Design

### Embedding Pipeline Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                  Document Created/Updated                     │
│                     (trigger or event)                        │
└──────────────────────────────────────────────────────────────┘
                            │
                            ▼
┌──────────────────────────────────────────────────────────────┐
│                    EmbeddingService                           │
│  1. Check if embeddings exist & content unchanged             │
│  2. If changed: delete old embeddings                         │
│  3. Chunk document content (RecursiveCharacterTextSplitter)   │
│  4. Generate embeddings via OpenAI (batched)                  │
│  5. Store in document_embeddings table                        │
│  6. Update document metadata (content_hash, embedding_count)  │
└──────────────────────────────────────────────────────────────┘
           │                                       │
           ▼                                       ▼
┌─────────────────────┐              ┌────────────────────────┐
│  OpenAI API         │              │  PostgreSQL (pgvector) │
│  text-embedding-    │              │  document_embeddings   │
│  3-small            │              │  table                 │
└─────────────────────┘              └────────────────────────┘
```

### Service Implementation

```python
# src/services/embedding_service.py

from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain.embeddings import OpenAIEmbeddings
from sqlalchemy.orm import Session
from src.database.models import Document, DocumentEmbedding
import hashlib
import numpy as np

class EmbeddingService:
    def __init__(self, db: Session):
        self.db = db
        self.embeddings = OpenAIEmbeddings(model="text-embedding-3-small")
        self.text_splitter = RecursiveCharacterTextSplitter(
            chunk_size=500,
            chunk_overlap=50,
            length_function=len,
            separators=["\n\n", "\n", " ", ""]
        )

    def generate_embeddings(self, document_id: str):
        """Generate and store embeddings for document"""
        # 1. Get document
        document = self.db.query(Document).filter_by(id=document_id).first()
        if not document or not document.content_markdown:
            return

        # 2. Check if embeddings already exist
        content_hash = self._compute_hash(document.content_markdown)
        existing_hash = document.metadata.get('content_hash')

        if existing_hash == content_hash:
            print(f"Embeddings up to date for document {document_id}")
            return

        # 3. Delete old embeddings
        self.db.query(DocumentEmbedding).filter_by(document_id=document_id).delete()

        # 4. Chunk content
        chunks = self.text_splitter.split_text(document.content_markdown)

        # 5. Generate embeddings (batched)
        embedding_vectors = self.embeddings.embed_documents(chunks)

        # 6. Store embeddings
        for idx, (chunk, embedding) in enumerate(zip(chunks, embedding_vectors)):
            doc_embedding = DocumentEmbedding(
                document_id=document_id,
                chunk_text=chunk,
                chunk_index=idx,
                embedding=embedding,  # pgvector column
                metadata={'chunk_size': len(chunk)}
            )
            self.db.add(doc_embedding)

        # 7. Update document metadata
        document.metadata = document.metadata or {}
        document.metadata['content_hash'] = content_hash
        document.metadata['embedding_count'] = len(chunks)
        document.metadata['embeddings_generated_at'] = datetime.utcnow().isoformat()

        self.db.commit()

    def search_similar(
        self,
        query_text: str,
        top_k: int = 10,
        document_type: str = None
    ) -> List[DocumentEmbedding]:
        """Search for similar document chunks"""
        # Generate query embedding
        query_embedding = self.embeddings.embed_query(query_text)

        # Build query with pgvector similarity
        query = self.db.query(
            DocumentEmbedding,
            DocumentEmbedding.embedding.cosine_distance(query_embedding).label('distance')
        )

        # Apply filters
        if document_type:
            query = query.join(Document).filter(Document.document_type == document_type)

        # Order by similarity and limit
        results = query.order_by('distance').limit(top_k).all()

        return [result[0] for result in results]

    def get_relevant_context(self, document_id: str, max_chunks: int = 5) -> str:
        """Get relevant context from ancestor documents"""
        # Get current document
        document = self.db.query(Document).filter_by(id=document_id).first()

        # Get ancestors (use RelationshipService)
        from src.services.relationship_service import RelationshipService
        rel_service = RelationshipService(self.db)
        ancestors = rel_service.get_ancestors(document_id)

        if not ancestors:
            return ""

        # Use document content as query
        query_text = document.content_markdown[:1000] if document.content_markdown else document.title

        # Search embeddings from ancestor documents
        ancestor_ids = [str(a.id) for a in ancestors]
        query_embedding = self.embeddings.embed_query(query_text)

        results = self.db.query(DocumentEmbedding).filter(
            DocumentEmbedding.document_id.in_(ancestor_ids)
        ).order_by(
            DocumentEmbedding.embedding.cosine_distance(query_embedding)
        ).limit(max_chunks).all()

        # Format as context
        context_parts = []
        for emb in results:
            doc = self.db.query(Document).filter_by(id=emb.document_id).first()
            context_parts.append(f"## From {doc.title}\n{emb.chunk_text}")

        return "\n\n".join(context_parts)

    def _compute_hash(self, content: str) -> str:
        """Compute SHA256 hash of content"""
        return hashlib.sha256(content.encode()).hexdigest()
```

### pgvector Index Creation

```sql
-- Create IVFFlat index for faster similarity search
-- Lists: sqrt(total_rows) is a good starting point
CREATE INDEX idx_document_embeddings_vector
ON document_embeddings
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- Analyze table for optimal query planning
ANALYZE document_embeddings;
```

## Dependencies

**Blockers:**
- F1-E2: Database Schema Design (document_embeddings table with pgvector)
- F1-E4: SQLAlchemy ORM Models (DocumentEmbedding model)

**Parallel Work:**
- Can start while F1-E5 (Relationships) is in progress

**Enables:**
- F17: RAG-Powered Context Retrieval
- F3: LangChain Integration (context building)

## Testing Strategy

### Unit Tests
- Document chunking with various content sizes
- Content hash computation
- Embedding generation (mock OpenAI)
- Incremental update logic

### Integration Tests
- Full embedding pipeline with real database
- Vector similarity search with test data
- Parent context retrieval with hierarchy
- Idempotency (generate embeddings twice, only store once)

### Performance Tests
- Embedding generation for 10KB document (< 5 seconds)
- Similarity search across 10K embeddings (< 500ms)
- Batch embedding of 100 chunks (< 10 seconds)

### Test Coverage Target
- 85% coverage for embedding service

## Definition of Done

- [ ] Embedding generation working with OpenAI API
- [ ] Document chunking strategy implemented
- [ ] Embeddings stored in pgvector column
- [ ] Similarity search returning relevant results
- [ ] Incremental updates (only embed changed content)
- [ ] Parent context retrieval functional
- [ ] Unit tests passing with 85% coverage
- [ ] Integration tests passing
- [ ] Performance tests meet targets
- [ ] Code reviewed and approved
- [ ] Merged to main branch

## Risks & Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| OpenAI API costs too high | High | Batch requests, cache embeddings, incremental updates |
| pgvector performance degrades | High | IVFFlat indexing, partitioning, query optimization |
| Chunking strategy loses context | Medium | Tune chunk size/overlap, test with real documents |
| Embedding storage grows too large | Medium | Archive old embeddings, compression |

## Cost Estimation

**OpenAI Embedding Costs:**
- text-embedding-3-small: $0.020 per 1M tokens
- Average document: 2000 tokens = $0.00004
- 1000 documents: $0.04
- Very affordable for expected usage

---

**Status:** Ready for User Story Breakdown
**Estimated Duration:** 1 sprint (2 weeks)
**Next Action:** Create user stories US-F1-E6-S1 through US-F1-E6-S3
