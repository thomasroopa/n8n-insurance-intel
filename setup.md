# Setup Guide: RAG-Based Insurance Policy Analysis System

This guide provides step-by-step instructions for setting up the RAG system from scratch.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [n8n Setup](#n8n-setup)
3. [API Keys & Credentials](#api-keys--credentials)
4. [Pinecone Configuration](#pinecone-configuration)
5. [Workflow Import](#workflow-import)
6. [Webhook Configuration](#webhook-configuration)
7. [Testing the System](#testing-the-system)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

### Required Software

- **n8n** (v1.0+)
  - Self-hosted: Docker, npm, or desktop app
  - Cloud: n8n.cloud account
- **Node.js** (v18.0+) - if running n8n locally
- **Docker** (optional) - recommended for local n8n deployment

### Required API Accounts

You'll need active accounts and API keys for:

1. **Mistral AI** - https://console.mistral.ai/
   - Used for: OCR (document extraction) + Embeddings (vector generation)
   - Pricing: Pay-per-use (~$0.01 per document)
   
2. **Pinecone** - https://www.pinecone.io/
   - Used for: Vector database storage and similarity search
   - Pricing: Free tier available (1 index, 10K vectors)
   
3. **OpenAI** - https://platform.openai.com/
   - Used for: LLM-based answer generation
   - Pricing: Pay-per-token (~$0.002 per query with GPT-3.5-turbo)

### System Requirements

- **RAM**: Minimum 4GB (8GB recommended for local n8n)
- **Storage**: 2GB free space for n8n + workflow data
- **Network**: Stable internet connection for API calls
- **Browser**: Modern browser (Chrome, Firefox, Safari) for n8n UI

---

## N8N Setup

### Option 1: Docker (Recommended)

```bash
# Pull official n8n image
docker pull n8nio/n8n

# Run n8n with persistent data
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n

# Access n8n at http://localhost:5678
```

### Option 2: npm

```bash
# Install n8n globally
npm install -g n8n

# Start n8n
n8n start

# Access n8n at http://localhost:5678
```

### Option 3: n8n Cloud

1. Sign up at https://n8n.cloud/
2. Create a new instance
3. Wait for provisioning (2-3 minutes)
4. Access your cloud instance URL

### Post-Installation Setup

1. **Create Admin Account**
   - Open n8n in browser
   - Set up admin username and password
   - Note your credentials securely

2. **Enable Webhooks**
   - Go to Settings → General
   - Ensure "Webhook URL" is set (auto-configured)
   - For Docker: May need to expose webhook port

---

## API Keys & Credentials

### 1. Mistral AI Setup

**Sign Up**
```
1. Visit: https://console.mistral.ai/
2. Create account (GitHub/Google/Email)
3. Verify email
```

**Generate API Key**
```
1. Navigate to "API Keys" in console
2. Click "Create new secret key"
3. Name: "n8n-rag-system"
4. Copy key immediately (shown only once)
```

**Add to n8n**
```
1. n8n → Credentials → Add Credential
2. Search "Mistral"
3. Select "Mistral AI API"
4. Paste API key
5. Test connection
6. Save as "Mistral Cloud - RAG"
```

### 2. Pinecone Setup

**Sign Up**
```
1. Visit: https://www.pinecone.io/
2. Create account
3. Verify email
```

**Generate API Key**
```
1. Go to "API Keys" section
2. Copy your default API key
3. Note your environment (e.g., "us-east-1-aws")
```

**Add to n8n**
```
1. n8n → Credentials → Add Credential
2. Search "Pinecone"
3. Select "Pinecone API"
4. Enter:
   - API Key: [your_key]
   - Environment: [your_environment]
5. Save as "Pinecone - RAG"
```

### 3. OpenAI Setup

**Sign Up**
```
1. Visit: https://platform.openai.com/signup
2. Create account
3. Add payment method (required for API)
```

**Generate API Key**
```
1. Navigate to "API Keys"
2. Click "Create new secret key"
3. Name: "n8n-insurance-rag"
4. Copy key
```

**Add to n8n**
```
1. n8n → Credentials → Add Credential
2. Search "OpenAI"
3. Select "OpenAI API"
4. Paste API key
5. Test connection
6. Save as "OpenAI - RAG"
```

---

## Pinecone Configuration

### Create Vector Index

**Via Pinecone Console**

```
1. Log in to Pinecone console
2. Click "Create Index"
3. Configure:
   Index Name:    Provide a name ( eg: insurance-rag-index)
   Dimensions:    1024
   Metric:        cosine
   Pod Type:      Serverless (recommended)
   Cloud:         AWS
   Region:        us-east-1
4. Click "Create Index"
5. Wait for provisioning (~30 seconds)
```

**Via Python Script (Alternative)**

```python
import pinecone

# Initialize
pinecone.init(api_key="your_api_key")

# Create index
pinecone.create_index(
    name="insurance-rag-index",
    dimension=1024,
    metric="cosine",
    spec=pinecone.ServerlessSpec(
        cloud='aws',
        region='us-east-1'
    )
)
```

### Verify Index Creation

```
1. Go to "Indexes" in Pinecone console
2. Should see "insurance-rag-index" with status "Ready"
3. Note the index endpoint URL (needed for n8n)
```

---

## Workflow Import

### Download Workflow File

The workflow JSON file should be in `exports/workflow.json`. If you're setting this up from the repository:

```bash
git clone <repository-url>
cd RAG-Insurance-Policy-Analysis
# Workflow file at: exports/workflow.json
```

### Import Steps

**Method 1: Via n8n UI**

```
1. Open n8n dashboard
2. Click "+" (Add Workflow)
3. Click "Import from File"
4. Select exports/workflow.json
5. Workflow will open in editor
```

**Method 2: Via URL (if hosted)**

```
1. n8n → Workflows → Import from URL
2. Paste: [url-to-workflow.json]
3. Click Import
```

### Post-Import Configuration

After importing, you'll see credential warnings. Update these:

**Step-by-Step Credential Mapping**

1. **Mistral AI Nodes** (3 nodes)
   - "Extract text" node → Select "Mistral Cloud - RAG"
   - "Embeddings: Mistral Cloud (loop)" → Select "Mistral Cloud - RAG"
   - "Embeddings Mistral Cloud1" → Select "Mistral Cloud - RAG"

2. **Pinecone Nodes** (2 nodes)
   - "Pinecone Vector Store - Ingest" → Select "Pinecone - RAG"
   - "Pinecone Vector Store - Query" → Select "Pinecone - RAG"
   - Update "Index Name" field: `insurance-rag-index`

3. **OpenAI Node** (1 node)
   - "AI Agent" or "OpenAI Chat Model" → Select "OpenAI - RAG"
   - Verify model: `gpt-3.5-turbo` (or `gpt-4` if available)

4. **Save Workflow**
   - Click "Save" in top-right
   - Name: "Insurance RAG - Production"
   - Add description (optional)

---

## Webhook Configuration

### Ingestion Webhook (Upload Form)

**Find Webhook URL**
```
1. Open workflow in n8n editor
2. Locate "On form submission" node (start of ingestion phase)
3. Click the node
4. Copy "Webhook URL" from node settings
```

**Configure Form**
```
Form Configuration:
- Method: POST
- Form Title: "upload PDFs for RAG"
- Form Description: "For insurance"
- Form Fields:
  - Field 1: File upload (up to 2 PDFs)
  - Field 2: Submit button
```

**Test Webhook**
```
1. Open webhook URL in browser
2. Should see upload form
3. Try uploading a test PDF
4. Check n8n execution log for success
```

### Chat Webhook (Query Interface)

**Find Webhook URL**
```
1. Locate "When chat message received" node (start of query phase)
2. Copy "Webhook URL" from node settings
```

**Test Chat**
```
1. Use n8n's built-in chat interface OR
2. Open webhook URL in browser (if form-based) OR
3. Integrate with custom frontend
```

### Production Webhook Setup (Optional)

For production deployments:

**Custom Domain**
```
1. Set up reverse proxy (nginx/Apache)
2. Point domain to n8n instance
3. Enable HTTPS (Let's Encrypt)
4. Update webhook URLs in workflow
```

**Example nginx Config**
```nginx
server {
    listen 80;
    server_name rag.yourdomain.com;

    location / {
        proxy_pass http://localhost:5678;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## Testing the System

### Test 1: Document Ingestion

**Prepare Test Document**
```
Use any insurance policy PDF, or create a test PDF with:
- Coverage sections
- Tables (premiums, benefits)
- Exclusions and conditions
```

**Run Ingestion**
```
1. Open upload form webhook URL
2. Upload test PDF
3. Click Submit
4. Monitor n8n execution:
   - Should complete in 5-10 seconds
   - Check for "Success" status
   - Verify no error nodes
```

**Verify in Pinecone**
```
1. Go to Pinecone console
2. Open "insurance-rag-index"
3. Check "Vector Count" - should increase
4. Query random text to see results
```

### Test 2: Query Retrieval

**Run Test Query**
```
1. Open chat webhook or interface
2. Send test question:
   "What are the maternity coverage conditions?"
3. Expected response:
   - Answer with policy details
   - Source citations [Policy_Name, Page X]
   - Completion in <5 seconds
```

**Validate Results**
```
✅ Answer is relevant to question
✅ Citations include policy name + page number
✅ No hallucinations (answer matches source)
✅ Response is well-formatted
```

### Test 3: Edge Cases

```
Test Query 1: "What is not covered?"
- Should retrieve exclusions section
- Should list negative conditions

Test Query 2: "Compare deductibles for Gold vs Silver plan"
- Should retrieve multiple policy sections
- Should compare side-by-side

Test Query 3: "नमस्ते" (non-English)
- Should gracefully handle or decline
- Should not error
```

### Performance Benchmarking

**Track Execution Times**
```
1. n8n → Executions → View history
2. Note times for:
   - Simple PDF: ~5 seconds
   - Complex PDF: ~10 seconds
3. Compare with metrics in README
```

---

## Troubleshooting

### Common Issues

#### Issue 1: "Pinecone Index Not Found"

**Symptom**: Error during ingestion: "Index 'insurance-rag-index' does not exist"

**Solution**:
```
1. Verify index name in Pinecone console
2. Update "Pinecone Vector Store" node in n8n
3. Ensure index is "Ready" status (not "Initializing")
4. Re-run workflow
```

#### Issue 2: "Mistral API Rate Limit"

**Symptom**: "Rate limit exceeded" error during OCR

**Solution**:
```
1. Add delay between requests (Wait node)
2. Upgrade Mistral AI plan for higher limits
3. Process documents in smaller batches
```

#### Issue 3: "Embedding Dimension Mismatch"

**Symptom**: Pinecone error: "Vector dimension 768 does not match index dimension 1024"

**Solution**:
```
1. Verify embedding model is "mistral-embed" (not text-embedding-ada-002)
2. If using OpenAI embeddings by mistake:
   - Delete Pinecone index
   - Recreate with dimension 1536
3. Ensure same model for ingestion and query
```

#### Issue 4: "Webhook Not Responding"

**Symptom**: Form URL returns 404 or times out

**Solution**:
```
1. Check workflow is activated (toggle in top-right)
2. Restart n8n instance (if self-hosted)
3. Verify firewall allows port 5678
4. Check webhook node settings → "Respond" is enabled
```

#### Issue 5: "No Results Returned"

**Symptom**: Query returns empty or "I don't know"

**Solution**:
```
1. Verify documents were successfully ingested:
   - Check Pinecone vector count
   - Review ingestion execution logs
2. Lower similarity threshold in Pinecone node
3. Check if query embedding model matches ingestion
```

#### Issue 6: "OpenAI Token Limit Exceeded"

**Symptom**: Error: "This model's maximum context length is 4096 tokens"

**Solution**:
```
1. Reduce "Top K" in Pinecone retrieval (from 4 to 2)
2. Decrease chunk size in text splitter (from 800 to 500)
3. Upgrade to gpt-4 (larger context window)
```

### Debug Mode

**Enable Detailed Logging**
```
1. n8n → Settings → Log level → Debug
2. Re-run workflow
3. Check logs for detailed error messages
```

**Inspect Node Data**
```
1. Click any node after execution
2. View "Output" tab
3. Check JSON data structure
4. Verify data format matches expectations
```

### Performance Optimization

**Slow Ingestion (>15 seconds)**
```
1. Check Mistral API latency (network issues)
2. Reduce chunk overlap (from 80 to 40)
3. Process fewer documents per batch
```

**High API Costs**
```
1. Switch OpenAI model: gpt-4 → gpt-3.5-turbo
2. Implement caching for common queries
3. Reduce Top K retrieval count
```

### Getting Help

**Official Documentation**
- n8n: https://docs.n8n.io/
- Pinecone: https://docs.pinecone.io/
- Mistral AI: https://docs.mistral.ai/

**Community Support**
- n8n Forum: https://community.n8n.io/
- Pinecone Discord: https://discord.gg/pinecone

**Debugging Checklist**
```
☐ All credentials configured correctly
☐ Pinecone index exists and is "Ready"
☐ Workflow is activated (not draft)
☐ Webhooks are accessible (not blocked by firewall)
☐ API keys have sufficient credits/quota
☐ Test documents are valid PDFs (not corrupted)
☐ Embedding dimensions match (1024 for Mistral)
☐ Internet connection is stable
```

---

## Next Steps

After successful setup:

1. **Customize the system**: Modify text splitter parameters, adjust retrieval count, experiment with different LLMs
2. **Add more documents**: Upload your insurance policy library
3. **Monitor performance**: Track execution times and optimize bottlenecks
4. **Implement security**: Add authentication, rate limiting, input validation
5. **Deploy to production**: Set up custom domain, HTTPS, monitoring

Refer to [README.md](README.md) for architecture details and performance metrics.

---

## Configuration Reference

### Environment Variables (Optional)

If deploying via Docker Compose, create `.env` file:

```bash
# n8n Configuration
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=your_secure_password

# Mistral AI
MISTRAL_API_KEY=your_mistral_api_key

# Pinecone
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_ENVIRONMENT=us-east-1-aws
PINECONE_INDEX=insurance-rag-index

# OpenAI
OPENAI_API_KEY=your_openai_api_key

# Webhook URLs (auto-generated by n8n)
WEBHOOK_URL_BASE=https://your-n8n-instance.com
```

### Docker Compose (Complete Setup)

```yaml
version: '3.8'

services:
  n8n:
    image: n8nio/n8n:latest
    container_name: insurance-rag-n8n
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=${N8N_BASIC_AUTH_USER}
      - N8N_BASIC_AUTH_PASSWORD=${N8N_BASIC_AUTH_PASSWORD}
      - WEBHOOK_URL=https://your-domain.com
    volumes:
      - n8n_data:/home/node/.n8n
      - ./exports:/home/node/exports

volumes:
  n8n_data:
```

Run with:
```bash
docker-compose up -d
```

---

**Setup Complete!**

You should now have a fully functional RAG system for insurance policy analysis. If you encounter any issues not covered here, check the Troubleshooting section or refer to the official documentation links provided.
