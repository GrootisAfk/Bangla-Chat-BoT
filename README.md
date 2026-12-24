# Bangla Question Answering Chatbot

Give it a passage in Bangla and ask a question about it in Bangla; it answers in Bangla from the passage.

The model underneath is an English BERT fine-tuned on SQuAD 2.0. Translation connects the two languages:

```
Bangla passage + question → English → BERT finds the answer → Bangla
```

## Example

**Passage (shortened):** ঢাকা বাংলাদেশের রাজধানী এবং অন্যতম গুরুত্বপূর্ণ শহর। এটি বুরিগঙ্গা নদীর তীরে অবস্থিত।

**Question:** ঢাকা কোন নদীর তীরে অবস্থিত?

**Answer:** বুরিগাঙ্গা নদী।

## Files

| File | Purpose |
|---|---|
| `Bangla Chatbot Model Train.ipynb` | Fine-tunes `bert-base-uncased` on SQuAD 2.0 |
| `Model_RUN.ipynb` | Loads the trained model and answers questions |

## Try it

You don't need to train anything; the trained model is on Google Drive.

1. Download the [model folder](https://drive.google.com/drive/folders/10fKemt0_iUhpP3hpwJeUIkkbTvxUM80C?usp=sharing) and upload it to your own Drive.
2. Open `Model_RUN.ipynb` in Google Colab and mount your Drive.
3. Set `save_dir` to the model's path in your Drive.
4. Run the cells, then enter a passage and a question when asked.

## Training

| Setting | Value |
|---|---|
| Base model | `bert-base-uncased` |
| Data | SQuAD 2.0, 86,821 training question-answer pairs |
| Epochs | 3 |
| Batch size | 16 |
| Learning rate | 2e-5 |
| Training loss | 1.93 → 0.87 |

## Limitations

- Answers are pieces of the passage, so the bot can't answer from general knowledge.
- It was trained only on questions that have an answer, so it will always try to give one.
- Translation errors carry through to the answer, and translation needs an internet connection.
- Accuracy (exact match or F1) hasn't been measured. The validation loss in the training notebook isn't reliable, because the validation answers were never given end positions.

## Built with

PyTorch, Hugging Face Transformers, googletrans
