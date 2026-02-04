# Conversational Intelligence Engine

![Project Poster](images/Ai_report_maker_poster.jpg)

*The poster above showcases the visual identity of the Conversational Intelligence Engine, representing the seamless transformation of audio conversations into structured, actionable intelligence. This visual design emphasizes the sophisticated AI pipeline that processes raw audio through multiple advanced machine learning stages to deliver comprehensive meeting insights.*

## Overview

**Conversational Intelligence Engine** is an enterprise-grade AI solution designed to transform audio conversations into comprehensive, structured reports. Built by a senior AI engineer with expertise in speech processing, natural language understanding, and large language model integration, this platform leverages cutting-edge machine learning models to deliver production-ready meeting intelligence.

This system demonstrates advanced capabilities in:
- **Automatic Speech Recognition (ASR)**: Implementing state-of-the-art transformer-based models for high-accuracy transcription
- **Speaker Diarization**: Advanced neural network architectures for multi-speaker identification and separation
- **Natural Language Processing**: Sophisticated text processing and semantic understanding pipelines
- **Large Language Model Integration**: Seamless orchestration of multiple LLM backends (GPT, GEMMA, MISTRAL, BART) with intelligent context management
- **Production Engineering**: Robust error handling, performance optimization, and scalable architecture design

## Technical Architecture

The Conversational Intelligence Engine implements a sophisticated multi-stage processing pipeline that transforms raw audio into structured intelligence:

### 1. Audio Preprocessing & Transcription

The system employs **Whisper Large v3**, OpenAI's most advanced automatic speech recognition model, to convert audio recordings into accurate text transcriptions. This stage includes:

- **Audio Format Normalization**: Automatic conversion and preprocessing of various audio formats (WAV, MP3, etc.)
- **Timestamp Generation**: Precise temporal alignment of transcribed text with audio timestamps
- **Language Detection**: Automatic language identification with support for French and English
- **Quality Optimization**: Audio enhancement and noise reduction preprocessing

**Technical Implementation**: The Whisper model is loaded dynamically with GPU acceleration support when available, ensuring optimal performance for both CPU and GPU environments.

### 2. Speaker Diarization

**Pyannote.v3** speaker diarization model identifies and separates different speakers throughout the audio recording. This advanced neural network architecture provides:

- **Multi-Speaker Identification**: Automatic detection of speaker changes and boundaries
- **Speaker Embedding**: Deep learning-based speaker representation for consistent identification
- **Temporal Alignment**: Precise timestamp mapping for each speaker segment
- **Robustness**: Handles overlapping speech, background noise, and variable audio quality

**Technical Implementation**: The diarization pipeline uses state-of-the-art clustering algorithms combined with deep speaker embeddings to achieve high accuracy even in challenging acoustic environments.

### 3. Annotated Transcription Generation

The system intelligently merges transcription and diarization outputs to create a comprehensive annotated transcript featuring:

- **Speaker-Labeled Segments**: Each utterance is tagged with its corresponding speaker identity
- **Temporal Metadata**: Precise start and end timestamps for every segment
- **Structured Format**: JSON-based intermediate representation for downstream processing
- **Text Normalization**: Advanced NLP preprocessing including punctuation restoration and capitalization

### 4. Intelligent Summarization Pipeline

The dialogue is processed through a sophisticated summarization pipeline that handles context window limitations intelligently:

#### Sub-Summary Generation

- **Context-Aware Processing**: The system automatically splits long dialogues when they exceed model context windows
- **Multi-Model Support**: Seamless integration with multiple LLM backends:
  - **GPT-3.5 Turbo**: High-performance cloud-based inference with exceptional quality
  - **GEMMA-2B/7B**: Open-source models with fine-tuning capabilities for domain-specific optimization
  - **MISTRAL-7B**: Local inference with quantized models for privacy-sensitive deployments
  - **BART**: Specialized summarization model optimized for extractive and abstractive summarization
- **Speaker-Specific Summaries**: Individual summaries generated for each speaker's contributions
- **Semantic Coherence**: Advanced prompt engineering ensures context preservation across splits

#### Conclusion Generation

- **Hierarchical Summarization**: Sub-summaries are further processed to generate comprehensive meeting conclusions
- **Multi-Level Abstraction**: The system creates summaries at different levels of detail
- **Key Point Extraction**: Automatic identification and highlighting of critical discussion points

### 5. Report Generation

The final stage produces professional markdown reports containing:

- **Complete Annotated Transcription**: Full dialogue with speaker labels and timestamps
- **Structured Summaries**: Organized sub-summaries by speaker and topic
- **Executive Conclusion**: High-level overview suitable for stakeholders
- **Professional Formatting**: Clean, readable markdown with proper structure and hierarchy

## Flow-Chart

```mermaid
graph TD;
    A[Audio file .wav/.mp3]-->
    B(Preprocess audio)-->C(Transcription)
    B(Pre-process audio)-->D(Diarization)
    E(Pre-process_dialogue)
    C-->|text + timestamp|E
    D-->|speaker_id + timestamp|E
    E --> F{token length <
     context window}
    F -->|YES| G[Summarize dialogue]
    F -->|NO| H[Split Dialogue] --> F
    G --> I{token length <
    context window}
    I -->|YES| J[Generate conclusion]
    I -->|NO| K[Split Summarize] --> I
    L[Generate Report]
    J --> |conclusion| L
    G --> |content summarize| L
    E --> |full transcription| L
```

*This flowchart illustrates the sophisticated processing pipeline, demonstrating the intelligent context management system that automatically handles token limitations through recursive splitting and merging strategies. The architecture ensures optimal utilization of model context windows while maintaining semantic coherence across all processing stages.*

## Core Features

### Production-Ready Capabilities

- **Multi-Language Support**: Currently optimized for French, with English support available
- **Automatic Speech Recognition**: State-of-the-art ASR with precise timestamp generation
- **Advanced Speaker Diarization**: Neural network-based speaker identification with temporal alignment
- **Annotated Transcription**: Comprehensive transcripts with speaker labels, timestamps, and structured formatting
- **Intelligent Summarization**: Multi-level summarization with automatic context management
- **Executive Reporting**: Professional markdown reports with structured content organization
- **Performance Optimization**: GPU acceleration support with automatic fallback to CPU
- **Benchmarking & Logging**: Comprehensive performance tracking and analysis tools

### Technical Excellence

- **Model Orchestration**: Seamless integration of multiple LLM providers with unified interface
- **Context Management**: Intelligent token window handling with automatic splitting and merging
- **Error Handling**: Robust error recovery and graceful degradation
- **Scalability**: Architecture designed for processing meetings of varying lengths
- **Reproducibility**: Deterministic processing with hash-based caching for efficiency

### Future Roadmap

- **Enhanced Multilingual Support**: Expansion to additional languages with automatic language detection
- **Domain-Specific Models**: Integration of specialized models (e.g., CamemBERT for French NLP)
- **Interactive GUI**: Web-based interface for intuitive user interaction
- **Intelligent Speaker Naming**: Automatic speaker identification and naming using voice biometrics
- **Key Moment Extraction**: Automatic identification and extraction of critical discussion points
- **Topic Modeling**: Automatic topic extraction and categorization
- **Sentiment Analysis**: Emotional tone and sentiment tracking throughout conversations
- **Multi-Format Export**: Support for PDF, DOCX, and other professional document formats
- **Visual Analytics**: Automatic generation of charts and visualizations for meeting insights

## Installation

### Prerequisites

- Python 3.8 or higher
- CUDA-capable GPU (optional, for accelerated processing)
- Sufficient disk space for model downloads (approximately 5-10 GB)

### Setup Instructions

1. **Environment Setup**
   ```bash
   # Create a virtual environment
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure API Keys**
   
   Create a `.env` file in the root directory with your API credentials:
   ```.env
   HUGGING_FACE=your_huggingface_token_here
   OPENAI_KEY=your_openai_api_key_here
   ```

4. **Download NLP Models**
   
   For French language processing:
   ```bash
   python -m spacy download fr_core_news_lg
   python -m spacy download fr_dep_news_trf
   ```

5. **Optional: Local LLM Setup**
   
   For MISTRAL-7B local inference, install `llama_cpp` according to your system specifications. Note that installation procedures vary based on your operating system and GPU configuration.

### Language Model Requirements and Specifications

The platform supports multiple language model backends, each optimized for different use cases:

- **GPT-3.5-Turbo**: 
  - Cloud-based inference with exceptional performance
  - Requires OpenAI API credentials
  - Optimal for production deployments requiring highest quality
  - Fast inference speed with reliable uptime

- **GEMMA-2B/7B**: 
  - Open-source models with fine-tuning capabilities
  - Requires Hugging Face authentication
  - Free tier available with rate limits
  - Custom fine-tuned variants available for domain-specific optimization

- **MISTRAL-7B**: 
  - Local inference with quantized 4-bit models
  - Complete privacy and data sovereignty
  - Requires local computational resources
  - Suitable for sensitive or offline deployments

- **BART**: 
  - Specialized summarization model by Meta
  - Open-source and free
  - Optimized for extractive summarization
  - Currently optimized for English language processing

## Usage

### Basic Usage

Run the main processing script with your audio file:

```bash
python main.py /path/to/your/audio/file --mode prod --llm gpt
```

### Advanced Options

The system supports multiple execution modes and language model backends:

**Execution Modes:**
- `prod`: Production mode with optimized performance (default)
- `dev`: Development mode with detailed logging and benchmarking
- `build_dataset`: Dataset generation mode for training data creation

**Language Model Selection:**
- `gpt`: GPT-3.5-Turbo - **Recommended for production: highest quality and speed**
- `gemma-7b`: GEMMA-7B - Balanced performance with open-source flexibility
- `gemma-2b`: GEMMA-2B - Fast inference with reduced computational requirements
- `mistral`: MISTRAL-7B - Local inference for privacy-sensitive deployments
- `bart`: BART-Large-CNN - Specialized summarization, optimal for longer meetings

**Example Commands:**

```bash
# Production mode with GPT
python main.py audio/meeting.wav --mode prod --llm gpt

# Development mode with benchmarking
python main.py audio/meeting.wav --mode dev --llm gemma-2b

# English language processing
python main.py audio/meeting.wav --lang en --llm gpt

# Verbose output for debugging
python main.py audio/meeting.wav --mode dev --llm gpt --verbose
```

### Output

The system generates comprehensive reports in the `report/markdown/` directory. Each report includes:

- Complete annotated transcription with speaker labels
- Timestamp-aligned dialogue segments
- Speaker-specific summaries
- Executive-level conclusion
- Professional markdown formatting

## Evaluation

### Quality Assessment

The Conversational Intelligence Engine employs a comprehensive evaluation framework to ensure consistent quality:

**Automated Metrics:**
- Transcription accuracy benchmarks
- Speaker diarization precision and recall
- Summarization coherence and relevance scores
- Processing time and resource utilization metrics

**Manual Evaluation:**
- Human evaluator assessments across multiple quality dimensions
- Structured evaluation forms covering clarity, accuracy, completeness, and relevance
- Comparative analysis across different model configurations

### Evaluation Criteria

Reports are evaluated across ten key dimensions:

1. **Clarity**: Language clarity and understandability (1-10 scale)
2. **Accuracy**: Faithfulness to original discussion content (1-10 scale)
3. **Completeness**: Coverage of all discussed topics (1-10 scale)
4. **Relevance**: Information relevance to meeting objectives (1-10 scale)
5. **Structure**: Organization and logical flow (1-10 scale)
6. **Grammar & Spelling**: Linguistic correctness (1-10 scale)
7. **Brevity**: Conciseness without information loss (1-10 scale)
8. **Action Items**: Clarity of next steps and responsibilities (1-10 scale)
9. **Objectivity**: Freedom from bias and personal interpretation (1-10 scale)
10. **Overall Quality**: Comprehensive quality assessment (1-10 scale)

Detailed evaluation methodologies and results are documented in the evaluation documentation.

## Technical Expertise Demonstrated

This project showcases advanced capabilities in:

### Machine Learning & AI
- **Deep Learning Architecture**: Implementation and optimization of transformer-based models
- **Model Fine-Tuning**: Custom model training and adaptation for domain-specific tasks
- **Multi-Model Orchestration**: Seamless integration of diverse ML frameworks and APIs
- **Performance Optimization**: GPU acceleration, quantization, and inference optimization

### Software Engineering
- **Production-Grade Code**: Robust error handling, logging, and monitoring systems
- **Architecture Design**: Scalable, maintainable system architecture
- **API Integration**: Complex third-party service integration with fallback mechanisms
- **Data Pipeline Engineering**: Efficient data processing pipelines with caching and optimization

### Natural Language Processing
- **Speech Processing**: Advanced ASR and speaker diarization implementation
- **Text Processing**: Sophisticated NLP pipelines for text normalization and enhancement
- **Summarization**: Multi-level abstractive and extractive summarization techniques
- **Context Management**: Intelligent handling of long-form content with token limitations

### DevOps & Infrastructure
- **Environment Management**: Comprehensive dependency and environment configuration
- **Performance Monitoring**: Benchmarking and performance tracking systems
- **Data Management**: Efficient storage and retrieval of intermediate processing results
- **Reproducibility**: Deterministic processing with hash-based caching

## License

This project is licensed under the MIT License, providing flexibility for both commercial and academic use.
