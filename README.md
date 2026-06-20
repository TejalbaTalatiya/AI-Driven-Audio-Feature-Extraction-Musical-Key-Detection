# AI-Driven-Audio-Feature-Extraction-Musical-Key-Detection
**AI-Driven Audio Feature Extraction & Musical Key Detection** | *Python, Librosa, SciPy, PyTorch*
* Built an automated Music Information Retrieval (MIR) pipeline translating raw acoustic instrument wave signals into real-time alphanumeric harmonic datasets.
* Implemented Short-Time Fourier Transforms (STFT) and Constant-Q Transforms to extract chroma vectors, reducing acoustic instrumental noise while isolating 12 discrete pitch classes.
* Engineered a custom template-matching classifier utilizing vector cosine similarity mechanics to automatically identify musical chords and scales from live audio feeds.
* Structured data outputs to interface natively with MIDI mapping pipelines, allowing live acoustic performances to automatically drive virtual synthesizers and film arrangements.
•	Short-Time Fourier Transform (STFT): Raw audio data cannot be analyzed statically. STFT divides the continuous signal into overlapping time frames, applying discrete Fourier transforms to extract transient frequency magnitudes.
•	Chroma Feature Extraction: Frequencies are collapsed into 12 distinct bins representing the octave-invariant pitch classes of the chromatic scale ($C, C\#, D... B$). This eliminates instrument-specific overtones while isolating the core pitch.
•	Template Matching Classifier: The extracted chroma vector is mathematically correlated against standardized binary pitch templates for major and minor chords using Cosine Similarity, calculating the precise harmonic identity.
