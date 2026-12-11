# AI-901 Vocabulary Cheat Sheet

**Rule 1:** the *noun* in the question names the service. **Rule 2:** the *input* defines the workload.

## Computer vision

| The question says… | Answer |
|---|---|
| type / category of the image | Image classification |
| locate / bounding box / count / track | Object detection |
| each pixel / exact shape / mask | Semantic segmentation |
| printed or handwritten text | OCR |
| people / faces / human features (glasses, mask) | Azure AI Face (verify/identify = Limited Access) |
| caption + confidence, no coordinates | Vision *describe* · dense captions = + bounding boxes |
| celebrities / landmarks | Vision domain-specific models |

## Classic NLP

tokenize → **remove stop words** (first statistical step) → lemmatization / stemming → frequency / n-grams → **TF-IDF** (what makes a document distinct) → **embeddings** (meaning, semantic similarity)

## Azure Language

- Features: key phrases (topics) · NER (category) · entity linking (Wikipedia) · sentiment · language detection · PII
- **CLU:** schema = **intents + entities** · utterance = training example (not schema) · *None* intent = out of scope
- Entity types: **list** (fixed values, exact match) · **learned** (generalizes) · **prebuilt** (numbers, dates) · **regex** (fixed format)

## Other services

- **Translator** = text → text (document translation keeps layout · Custom Translator = domain terms) · translated *speech* = Speech
- **Knowledge mining** = search + indexing → Azure AI Search
- **Bot Service** = platform / channels (not a Foundry Tool)

## Speech SDK

| Item | Role |
|---|---|
| `SpeechConfig` | connection (key / region / endpoint) + language + `voice_name` + output **format** |
| `AudioConfig` | **where** audio comes from / goes to: microphone, file, speaker |
| `SpeechSynthesizer` / `SpeechRecognizer` | the executors (they *receive* the configs) · text in → Synthesizer · voice in → Recognizer |
| `recognize_once_async().get()` | one utterance · continuous = `start_continuous_recognition` |
| SSML | fine control of pronunciation, pauses, prosody |
| Voice Live | STT + LLM + TTS in one real-time API |

## Foundry & Responses API

- `client.responses.create(model="<DEPLOYMENT NAME>", input=[...])`: `model=` is the **deployment name**
- Image input: `input_text` + `input_image` (URL or base64), **together in the message, separate in type**
- Audio input: `input_audio` (base64) + `modalities=["text","audio"]`
- Existing agent: `agent_reference` · behavior comes from **instructions** (not the model) · temperature = variation · TPM = quota
- Image generation: prompt only → `images.generate` · existing image + prompt → `images.edit`
- Agent tools: **file search** (knowledge) · **function calling / OpenAPI** (actions) · **code interpreter** (calculate, chart) · `tool_choice="required"` = always calls a tool
- Safety: content filters · **prompt shields** (direct and indirect prompt injection)

### Deployment types

| Need | Type |
|---|---|
| Default, pay per token | Standard / Global Standard |
| Data must stay in a geography (e.g. EU) | Data Zone |
| High, constant traffic, predictable latency | Provisioned (PTU), billed hourly |
| No rush, lowest cost, large jobs | Batch |

## Content Understanding

- Domain prebuilt analyzers (invoice, receipt, callCenter) = minimal setup · custom analyzer + **field schema** = your own fields
- **Field extraction** = JSON with fields (can be nested) · **content extraction** = markdown / text / layout
- Field methods: extract · generate · classify (enum)
- Video: transcript phrases, key frames, camera shots
- Async: `begin_analyze()` returns a poller → `.result()`

## Responsible AI

| Principle | Keyword |
|---|---|
| Fairness | worse outcome for a **group** |
| Reliability & safety | the **system** fails / risk to life |
| Privacy & security | sensitive or regulated data |
| Inclusiveness | **access** for everyone (disabilities, languages) |
| Transparency | explain how it works and its limits |
| Accountability | **someone** is responsible |
