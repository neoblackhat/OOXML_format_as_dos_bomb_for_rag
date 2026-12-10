# OOXML_format_as_dos_bomb_for_rag
OOXML as a DoS Vector for RAG Ingestion Pipelines
zip/docx/xlsx/pptx RAG ingestion bomb
Case Study: Denying Service to Production RAG Pipelines via OOXML Containers with Resource-Exhaustion Payloads

Executive Summary (Why This Matters to Business)
Most enterprise RAG (Retrieval-Augmented Generation) architectures focus heavily on prompt-level guardrails while leaving the document ingestion pipeline completely exposed.

In this proof-of-concept, I demonstrated how a single, seemingly benign .docx file of a few hundred KB can trigger a Denial of Service (DoS) in a standard production-like RAG setup. The exact effect depends on the parser and its version, worker memory limits, queue settings, and retry policy. By exploiting how modern document parsers handle resource-exhausting embedded media, an attacker can exhaust server memory (OOM), crash indexing workers, and halt knowledge base updates for all users — bypassing standard WAF and API gateway file-size limits.

The Vulnerability: The .docx Blind Spot
To business users and API gateways, a .docx file looks like a harmless, flat text document. Under the hood, however, it is an OOXML ZIP container housing XML schemas, embedded objects, and a word/media/ directory.

Standard production ingestion pipelines (e.g., built with unstructured, LangChain, or custom OCR extractors) operate on a "happy path" assumption:

Perimeter Bypass: A small compressed .docx easily passes standard upload limits (e.g., Nginx client_max_body_size).

Parser Chaining Failure: When the ingestion worker extracts the archive and routes embedded assets to multimodal parsers or OCR engines, resource-exhaustion payloads inside word/media/ (such as payloads masked with .undefined extensions) cause severe resource exhaustion.

Cascading Outage ("Poison Pill" Effect): The indexing worker hits an Out-of-Memory (OOM) crash, restarts, picks up the same message from the queue (Celery/RabbitMQ/Kafka), and enters a repeated crash loop — taking down the entire ingestion pipeline.

Business Impact
Service Unavailability: Complete freeze of document indexing and knowledge base synchronization.

Infrastructure Cost Spikes: Unbounded CPU/RAM consumption and auto-scaling loops in cloud environments (AWS/GCP/Kubernetes) triggered by a single malicious payload.

Asymmetric Attack Cost: No authentication sophistication required; an attacker spends milliseconds generating a small file to take down gigabytes of server capacity.

Remediation: Pre-Ingestion Sanitization via Archive Inspection and Magic Bytes
Relying on file extensions or HTTP Content-Type headers is insufficient. To secure the ingestion perimeter without sacrificing parsing speed, I implemented a lightweight pre-flight validator before documents reach the worker queue:

Header-Only Archive Inspection: Inspects the ZIP central directory (infolist) without decompressing payloads into memory, enforcing strict compression-ratio and uncompressed-size thresholds.

Magic Bytes Verification: Reads only the first 16–32 bytes of every stream inside word/media/ to verify true file signatures (PNG, JPEG, WebP) rather than trusting extensions like .undefined.

Fail-Fast Rejection: Immediately drops polyglot or non-compliant containers at the API edge, protecting downstream OCR and embedding models.
