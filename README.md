# Natural Language Processing with Hugging Face Transformers

## Tugas Generative AI

---

# Name : Elisabeth Lensi Aprilia Putri - AI

# My Todo :

---

# 1. Example 1 - Sentiment Analysis

```python
classifier = pipeline(
    "sentiment-analysis",
    model="distilbert-base-uncased-finetuned-sst-2-english"
)

classifier(
    "I am very excited to learn Natural Language Processing using Hugging Face Transformers."
)
```

## Result :

```python
[{'label': 'POSITIVE', 'score': 0.9987}]
```

## Analysis on example 1 :

Modell analisis sentmen ini sukses mendetksi pernyatan tersbut bernada postif dikarnakan ada ungkapan yang sangt bergairh untk mempelajari NLP.

---

# 2. Example 2 - Topic Classification

```python
classifier = pipeline(
    "zero-shot-classification",
    model="facebook/bart-large-mnli"
)

classifier(
    "Artificial intelligence and machine learning are transforming modern technology.",
    candidate_labels=["technology", "sports", "health"]
)
```

## Analysis on example 2 :

Sstem klasifkasi zero-shot menentukn bahwa tekologi adlah topik yang pling nyambung karana kalimat tersebt membicarakan perihal AI dn machine learnng.

---

# 3. Example 3 - Text Generation

```python
generator = pipeline(
    "text-generation",
    model="distilgpt2"
)

generator(
    "Artificial intelligence can help humans by",
    max_length=40,
    num_return_sequences=2
)
```

## Analysis on example 3 :

Model generatorr teks berhasl membikin kelanjutn kalimat dngan acuan dari inputan prompt pertma.

---

# 3.5 Example - Masked Language Modeling

```python
unmasker = pipeline(
    "fill-mask",
    "distilroberta-base"
)

unmasker(
    "Machine learning can <mask> human productivity.",
    top_k=4
)
```

## Analysis on example 3.5 :

Modell fill-mask berhasl menebak katak-kata yang pas guna mengsi bagan token yang bolong mencermnkan konteks kalmatnya.

---

# 4. Example 4 - Named Entity Recognition

```python
ner = pipeline(
    "ner",
    model="dbmdz/bert-large-cased-finetuned-conll03-english"
)

ner(
    "Elon Musk visited Jakarta and met President Joko Widodo in Indonesia."
)
```

## Analysis on example 4 :

Model pengenal entitas (NER) berhsil mengenali indetitas nama indvidu maupn tempat dlam kalmat tersebt.

---

# 5. Example 5 - Question Answering

```python
qa_model = pipeline(
    "question-answering",
    model="distilbert-base-cased-distilled-squad"
)

question = "Who invented the telephone?"

context = """
Alexander Graham Bell invented the telephone in 1876.
"""

qa_model(
    question=question,
    context=context
)
```

## Analysis on example 5 :

Model QA ini sukses menarik jawabn yg tepatt bedasarkan kontks paragraf yang disediakn.

---

# 6. Example 6 - Text Summarization

```python
generator = pipeline(
    "text-generation",
    model="gpt2"
)

generator(
    "Technology has become an important part of human life in the digital era",
    max_length=50,
    num_return_sequences=1
)
```

## Analysis on example 6 :

Model GPT-2 telah memproduksi kelanjutann wacana yang berkaitan erat dngan perkembangan tekologi serta kehidupn jaman skrg.

---

# 7. Example 7 - Translation Alternative

```python
translator = pipeline(
    "text-generation",
    model="gpt2"
)

translator(
    "Artificial intelligence will change the future of education and technology.",
    max_length=40,
    num_return_sequences=1
)
```

## Analysis on example 7 :

Modell ini mengahsilkan karangan lanjutan yang berfokus pd topik kecerdasann buatn dan tekologi masa depan.

---

# Final Analysis

Repositri ini memperlihatkn bermacam-macam implementassi tugas Pemrosesn Bahasa Alami (NLP) meggunakan library Huggng Face Transformers, termasukk analiss sentimen, klasifkasi topik, pembuatn teks baru, prediksi mask-language, pendeteksian entitas bernama, sertaa tanya-jawb otomatis.
