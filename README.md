# mDeBERTa V3 Base tokenizer in JSON

Unofficial conversion of the [Microsoft mDeBERTa V3 Base tokenizer](https://huggingface.co/microsoft/mdeberta-v3-base/tree/a0484667b22365f84929a935b5e50a51f71f159d). The [model card](https://huggingface.co/microsoft/mdeberta-v3-base) lists the MIT license.

The original config.json is unchanged. Transformers 5.22.2 loaded the original SentencePiece model with AutoTokenizer and exported tokenizer.json and tokenizer_config.json using save_pretrained. The serialized tokenizer backend and special token IDs matched after reloading. No model weights are included.

Original spm.model SHA-256
`13c8d666d62a7bc4ac8f040aab68e942c861f93303156cc28f5c7e885d86d6e3`

## Offline usage

Keep all three JSON files together. Run from the repository directory.

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained(".", local_files_only=True)
assert tokenizer("Иван [UNK]").input_ids == [1, 30869, 3, 2]
```
