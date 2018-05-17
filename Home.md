# Welcome to the CJKToolkit wiki!

This project is just started. The goal is to create a high-quality open source toolkit for handling oriental characters, including Chinese, Japanese and Korean (typically called CJK). The current status in this area is that commonly used Chinese tools are separately maintained and it's hard to use and standardize. For example, one of the best conversion tools for Simplified and Traditional Chinese is OpenCC, however, it does not use statistical Chinese segmentation, which may be crucial for reliable conversion in a context-sensitive way. Other NLP features, such as Chinese segmentation, are mainly provided by different open source projects. There is not yet a unified package that includes all these features.

Therefore, we are creating this CJKToolkit to bring all common features of Chinese processing together in one project, and will make it accessible to all common programming languages (including C++, Java, Python, Javascript, etc).

## Features
* Conversion between Simplified and Traditional Chinese Characters
* Chinese Segmentation
* Phonetic lookup for common Chinese dialects (Mandarin, Cantonese, Wuu, etc.)
* Conversion between phonetic notations for Chinese (for example, pinyin and zhuyin).
* Conversion between Hiragana and Katakana
* Japanese morphological analysis
* Conversion between Hangul and Jamo 
* Conversion between Hangul and Hanja
* Korean morphological analysis