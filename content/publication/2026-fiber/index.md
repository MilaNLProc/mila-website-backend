---
# Documentation: https://sourcethemes.com/academic/docs/managing-content/

title: 'FIBER: A Multilingual Evaluation Resource for Factual Inference Bias'
authors:
- Evren Ayberk Munis
- Deniz Yilmaz
- Arianna Muti
- Cagri Toraman
date: 2026-05-13
doi: '10.63317/32j8kpkoevin'
publishDate: '2026-05-13'
publication_types:
- '1'
publication: 'Proceedings of the Fifteenth Language Resources and Evaluation Conference'
publication_short: 'LREC 2026'
abstract: 'Large language models are widely used across domains, yet there are
  concerns about their factual reliability and biases. Factual knowledge probing
  offers a systematic means to evaluate these aspects. Most existing benchmarks
  focus on single-entity facts and monolingual data. We therefore present FIBER,
  a multilingual benchmark for evaluating factual knowledge in single- and
  multi-entity settings. The dataset includes sentence completion,
  question-answering, and object-count prediction tasks in English, Italian, and
  Turkish. Using FIBER, we examine whether the prompt language induces inference
  bias in entity selection and how large language models perform on multi-entity
  versus single-entity questions. The results indicate that the language of the
  prompt can influence the model’s generated output, particularly for entities
  associated with the country corresponding to that language. However, this
  effect varies across different topics such that 31% of the topics exhibit
  factual inference bias score greater than 0.5. Moreover, the level of bias
  differs across languages such that Turkish prompts show higher bias compared
  to Italian in 83% of the topics, suggesting a language-dependent pattern. Our
  findings also show that models face greater difficulty when handling
  multi-entity questions than the single-entity questions. Model performance
  differs across both languages and model sizes. The highest mean average
  precision is achieved in English, while Turkish and Italian lead to noticeably
  lower scores. Larger models, including Llama-3.1-8B and Qwen-2.5-7B, show
  consistently better performance than smaller 3B-4B models.'
summary: ''
tags:
- Factual Inference Bias
- Multilingual Evaluation
- Bias
categories: []
featured: false
url_pdf: https://aclanthology.org/2026.lrec-1.95.pdf
url_code: 'https://github.com/metunlp/fiber'
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''
socialmedia_post: 'With FIBER, we show that the language you ask in can influence which facts LLMs surface.'
image:
  caption: ''
  focal_point: Center
  preview_only: false
projects:
- personae
slides: ''
---
