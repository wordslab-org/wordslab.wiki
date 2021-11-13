# Hub

On the Hugging Face Hub we are building the largest collection of models, datasets and metrics in order to democratize and advance AI for everyone. The Hugging Face Hub works as a central place where anyone can share and explore models and datasets.

## Repositories

The Hugging Face Hub hosts Git-based repositories which are storage spaces that can contain all your files.

These repositories have multiple advantages over other hosting solutions:
- versioning
- commit history and diffs
- branches

On top of that, Hugging Face Hub repositories have many other advantages:
- Repos provide useful metadata about their tasks, languages, metrics, etc.
- Anyone can play with the model directly in the browser!
- Training metrics charts are displayed if the repository contains TensorBoard traces.
- An API is provided to use the models in production settings.
- Over 10 frameworks such as 🤗 Transformers, Asteroid and ESPnet support using models from the Hugging Face Hub.

## Widgets

Many repos have a widget that allows anyone to do inference directly on the browser!

Here are some examples:
- Named Entity Recognition using spaCy.
- Image Classification using 🤗 Transformers
- Text to Speech using ESPnet.
- Sentence Similarity using Sentence Transformers.

You can try out all the widgets [here](https://huggingface-widgets.netlify.app/).

## Inference API

The Inference API allows you to send HTTP requests to models in the Hugging Face Hub. The Inference API is 2x to 10x faster than the widgets!

## Types of inference API and widget

To determine which pipeline and widget to display (text-classification, token-classification, translation, etc.), we analyze information in the repo such as the metadata provided in the model card and configuration files. 

This information is mapped to a single pipeline_tag. 

We choose to expose only one widget per model for simplicity.

For most use cases, the model type is determined from the tags. For example, if there is tag: text-classification in the metadata, the inferred pipeline_tag will be text-classification.

For 🤗 Transformers however, the model type is determined automatically from config.json. The architecture can be used to determine the type: for example, AutoModelForTokenClassification corresponds to token-classification.

You can always manually override your pipeline type with pipeline_tag: xxx in your model card metadata.

## Supported tasks

https://github.com/huggingface/huggingface_hub/blob/main/widgets/src/lib/interfaces/Types.ts

```
export enum PipelineType {
	/// nlp
	"text-classification"                                     = "Text Classification",
	"token-classification"                                    = "Token Classification",
	"table-question-answering"                                = "Table Question Answering",
	"question-answering"                                      = "Question Answering",
	"zero-shot-classification"                                = "Zero-Shot Classification",
	"translation"                                             = "Translation",
	"summarization"                                           = "Summarization",
	"conversational"                                          = "Conversational",
	"feature-extraction"                                      = "Feature Extraction",
	"text-generation"                                         = "Text Generation",
	"text2text-generation"                                    = "Text2Text Generation",
	"fill-mask"                                               = "Fill-Mask",
	"sentence-similarity"                                     = "Sentence Similarity",
	/// audio
	"text-to-speech"                                          = "Text-to-Speech",
	"automatic-speech-recognition"                            = "Automatic Speech Recognition",
	"audio-to-audio"                                          = "Audio-to-Audio",
	"audio-classification"                                    = "Audio Classification",
	"voice-activity-detection"                                = "Voice Activity Detection",
	/// computer vision
	"image-classification"                                    = "Image Classification",
	"object-detection"                                        = "Object Detection",
	"image-segmentation"                                      = "Image Segmentation",
	"text-to-image"                                           = "Text-to-Image",
	/// others
	"structured-data-classification"                          = "Structured Data Classification",
}
```

## Load/push from/to the Hub

You have access to the repos as with any other Git-based repository! You can even upload very large files.

# Repos

## Model cards

The model cards are markdown files that accompany the models and provide very useful information. They are extremely important for discoverability, reproducibility and sharing! 

They are the README.md file in any repo.

The model card should describe:
- the model
- its intended uses & potential limitations, including bias and ethical considerations as detailed in Mitchell, 2018
- the training params and experimental info (you can embed or link to an experiment tracking platform for reference)
- which datasets did you train on and your eval results

**Model card metadata**

The model cards have a YAML section that specify metadata. These are the fields

```
---
language: 
  - "List of ISO 639-1 code for your language"
  - lang1
  - lang2
thumbnail: "url to a thumbnail used in social sharing"
tags:
- tag1
- tag2
license: "any valid license identifier"
datasets:
- dataset1
- dataset2
metrics:
- metric1
- metric2
---
```

https://huggingface.co/docs/hub/model-repos#what-are-model-cards-and-why-are-they-useful