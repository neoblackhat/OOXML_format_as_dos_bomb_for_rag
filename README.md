# OOXML_format_as_ddos_bomb_for_rag
zip/docx/xlsx/pptx rag bomb

## Case Study: Denying Service to Production RAG Pipelines via Malformed `.docx` Containers

### Executive Summary (Why This Matters to Business)
Most enterprise RAG (Retrieval-Augmented Generation) architectures focus heavily on prompt-level guardrails while leaving the document ingestion pipeline completely exposed. 

In this proof-of-concept, I demonstrated how a single, seemingly benign **500 KB `.docx` file** can trigger a complete **Denial of Service (DoS)** in a standard production RAG setup. By exploiting how modern document parsers handle malformed internal media assets, an attacker can exhaust server memory (OOM), crash indexing workers, and halt knowledge base updates for all users—bypassing standard WAF and API gateway file-size limits.

---

### The Vulnerability: The `.docx` Blind Spot
To business users and API gateways, a `.docx` file looks like a harmless, flat text document. Under the hood, however, it is an **OOXML ZIP container** housing XML schemas, embedded objects, and a `word/media/` directory.

Standard production ingestion pipelines (e.g., built with `unstructured`, `LangChain`, or custom OCR extractors) operate on a "happy path" assumption:
1. **Perimeter Bypass:** A small compressed `.docx` easily passes standard upload limits (e.g., Nginx `client_max_body_size`).
2. **Parser Chaining Failure:** When the ingestion worker extracts the archive and routes embedded assets to multimodal parsers or OCR engines, malformed files inside `word/media/` (such as decompression payloads masked with `.undefined` extensions) cause severe resource exhaustion.
3. **Cascading Outage ("Poison Pill" Effect):** The indexing worker hits an Out-of-Memory (OOM) crash, restarts, picks up the same message from the queue (Celery/RabbitMQ/Kafka), and enters an infinite crash loop—taking down the entire ingestion pipeline.

---

### Business Impact
* **Service Unavailability:** Complete freeze of document indexing and knowledge base synchronization.
* **Infrastructure Cost Spikes:** Unbounded CPU/RAM consumption and auto-scaling loops in cloud environments (AWS/GCP/Kubernetes) triggered by a single malicious payload.
* **Asymmetric Attack Cost:** Zero authentication sophistication required; an attacker spends milliseconds generating a kilobyte-sized file to take down gigabytes of server capacity.

---

### Remediation: Pre-Ingestion Sanitization via Magic Bytes
Relying on file extensions or HTTP `Content-Type` headers is insufficient. To secure the ingestion perimeter without sacrificing parsing speed, I implemented a lightweight pre-flight validator before documents reach the worker queue:

* **Header-Only Archive Inspection:** Inspects the ZIP central directory (`infolist`) without decompressing payloads into memory, enforcing strict compression-ratio and uncompressed-size thresholds.
* **Magic Bytes Verification:** Reads only the first 16–32 bytes of every stream inside `word/media/` to verify true file signatures (PNG, JPEG, WebP) rather than trusting extensions like `.undefined`.
* **Fail-Fast Rejection:** Immediately drops polyglot or non-compliant containers at the API edge, protecting downstream OCR and embedding models.

