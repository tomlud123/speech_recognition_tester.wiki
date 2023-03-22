Original Doku: https://github.com/tomlud123/speech_recognition_tester/wiki/Project-documentation

Following document describes the integration of Vosk[^1] speech
recognition in android smartphone app. For this purpose, as part of a
university project a prototype app[^2] has been created.

## Introduction

### Project Description

This project contains an android app that serves as a prototype for
various speech recognition models. The app is forked from the official
vosk demo[^3] and modified so that users can test and compare the
effectiveness of selected speech recognition technologies in a easy way.
The app provides a simple and intuitive interface for management and
switching between different language models. The text recognized from
speech will be analysed within the app to create a specific JSON output
according to specific medical guidelines.

### Overview of Speech Recognition

Speech recognition or automatic speech recognition (ASR) is a technology
that enables the conversion of spoken words into text. The technology
has been around for several decades and has seen significant
improvements in accuracy and speed in recent years.

Speech recognition has numerous applications in various fields such as
healthcare, education, entertainment, and customer service, among
others. In healthcare, it is used to transcribe doctors’ notes and
medical records, while in education, it is used to improve accessibility
for students with disabilities. In entertainment, it is used in
voice-controlled games and virtual assistants, and in customer service,
it is used to provide voice-enabled services to customers.

Speech recognition works by analyzing speech patterns and translating
them into text. The technology is based on complex algorithms that use
machine learning and artificial intelligence to analyze and recognize
speech. There are various speech recognition models, including grammars,
dictionaries, and deep learning models.

### VOSK Framework

In today's state of art there are many speech recognition frameworks in use. One of them is Kaldi and it's extension Vosk. First advantage of Vosk is its offline functionality. This feature allows to obtain a data safety that is required for healthcare use case. Since the framework does not require an internet connection, there is no risk of data breaches or leakage, which can be crucial in sensitive use cases.

Another advantage of Vosk is its vast selection of language models to choose from. It supports a wide range of languages, including English, German, and many others. Additionally, Vosk provides pre-trained language models that can be customized to fit a specific use case, ensuring optimal performance. It is easy to set up, and its API is user-friendly, making it an excellent choice for developers who do not have a sound analysis background. The framework is also prepared to use in Android.

Alternative frameworks such as Google SR or Amazon Transcribe are not ideal for use cases that prioritize data safety. They require an internet connection and sends data to external servers. Using only Kaldi would be too complicated and requires professional knowledge of sound analysis, making it unsuitable for developers with small experience in this field.

In conclusion, VOSK is a good choice for developers who prioritize data safety, ease of use, and a wide selection of language models. Its offline functionality, mobile compatibility, and user-friendly API make it an attractive option.

## Vosk Installation

The Vosk website[^4] states as the way for installing Vosk importing an
existing demo project[^5] into Android Studio and then modifying it.

### Integration in existing app

This chapter explains how to add Vosk function to existing Android
project. Firstly, make sure you use mavenCentral repository (add
following code to top-level build.gradle).

`buildscript {`  
`   repositories {`  
`       mavenCentral()`  
`   }`  
`}`

Add following dependency. You can paste to build.gradle (:app).

`dependencies {`  
`   implementation group: 'com.alphacephei', name: 'vosk-android', version: '0.3.32+'`  
`}`

If you want to use microphone speech recognition, add following to
root's AndroidManifest.xml:

`   <uses-permission android:name="android.permission.RECORD_AUDIO" />`

If you want to use file speech recognition, add following to root's
AndroidManifest.xml:

`   <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />`

You will need also to grant access on your smartphone.

#### Speech models integration

Prepare models and add as a module to your app. You can copy for example
one of the following folders with models: [^6] or [^7]. To add the
models as a module to your app you can use "Project Structure" view in
android studio (ctrl+alt+lshift+s) -> Modules -> + -> Import -> select
the "models" folder. Then add following to the build.gradle (:app):

`   implementation 'net.java.dev.jna:jna:5.8.0@aar'`  
`   implementation project(':models')`

In settings.gradle in root you need to have:

`   include ':models', ':app'`

## Vosk Usage

Simplest speech recognition function that prints spoken text in Logcat
realize following Activity:

`class MainActivity : AppCompatActivity(), RecognitionListener {`  
`   private var selectedModelName = "model-en-us"`  
`   private var selectedModel: Model? = null`  
`   private var speechService: SpeechService? = null`  
`   override fun onCreate(savedInstanceState: Bundle?) {`  
`       super.onCreate(savedInstanceState)`  
`       setContentView(R.layout.activity_main)`  
`       initModel()`  
`       val button = findViewById`<Button>`(R.id.button)`  
`       button.setOnClickListener {`  
`           recognizeMicrophone()`  
`       }`  
`   }`  
`   private fun initModel() {`  
`       StorageService.unpack(this, selectedModelName, "model",`  
`           { model: Model ->`  
`               selectedModel = model`  
`               Log.d("SR", "Ready")`  
`           }`  
`       ) { exception: IOException ->`  
`           Log.d("SR", "Init model failed")`  
`       }`  
`   }`  
`   private fun recognizeMicrophone() {`  
`       if (speechService != null) {`  
`           Log.d("SR", "state_done")`  
`           speechService!!.stop()`  
`           speechService = null`  
`       } else {`  
`           Log.d("SR", "state_mic")`  
`           try {`  
`               val rec = Recognizer(selectedModel, 16000.0f)`  
`               speechService = SpeechService(rec, 16000.0f)`  
`               speechService!!.startListening(this)`  
`           } catch (e: IOException) {`  
`               Log.d("SR", "error mic")`  
`           }`  
`       }`  
`   }`  
`   override fun onPartialResult(hypothesis: String?) {`  
`       //do nothing`  
`   }`  
`   override fun onResult(hypothesis: String?) {`  
`       val text = hypothesis!!.substring(hypothesis.indexOf("text") + 7, hypothesis.indexOf("}") - 1)`  
`       Log.d("SR", text)`  
`   }`  
`   override fun onFinalResult(hypothesis: String?) {`  
`       //do nothing`  
`   }`  
`   override fun onError(exception: Exception?) {`  
`       //do nothing`  
`   }`  
`   override fun onTimeout() {`  
`       //do nothing`  
`   }`  
`}`

Take a look on my prototype and Vosk documentation[^8] to see better
usage examples.

## Vosk Speech Recognition Models

Descriptions and files to download are available here: [^13]. The models
differ mainly in size, language, error rate, speed, licence.

It seems that there is also a model adaptation possible: https://github.com/alphacep/vosk-android-demo/issues/199

## Prototype app

This chapter describes the prototype[^9] attached to this documentation.

### Installation

Import the project[^10] in Android Studio and run. You can also download
one of executable releases[^11] and run directly from smartphone.

### Usage and modification

The prototype app is prepared to test different speech recognition
technologies. The app is forked from the official Vosk demo[^12]. It can
test different Vosk language models. Google SR is now implemented yet.
The main upgrade made after the fork is a spinner view that contains
many speech recognition models and allows to choose one from a list.

The models can be found and replaced in root's "models" folder of the
project. Which models should be compiled needs to be defined in
build.gradle (:models). Some models can be heavy like 200 MB, so you can
need to generate a .hprof file in the project. Also, you need to update
model names in "MODELS"-Array in VoskActivity.

## Analysis of recognized text

In order to effectively analyze a recognized text, it is necessary to
convert the text into a structured format, such as JSON or XML. This
will allow for easy processing and extraction of specific information,
such as keywords or sentiment analysis. One way to convert the
recognized text into a JSON model is to use a natural language
processing (NLP) library, such as RASA, NLTK or spaCy, in Python. These
libraries provide methods for tokenization, lemmatization, and
part-of-speech tagging, which can then be used to extract keywords and
other meaningful information from the text. Important requirement for
end client can be easiness of expandability of grammars for analysis
(for example put new keywords).

### Frameworks

Rasa is an open-source framework for building conversational AI
applications, such as chatbots or voice assistants. It provides a range
of tools and components for building conversational interfaces,
including a conversational model, a dialogue management component, and
integrations with various messaging platforms. Rasa is built using
machine learning algorithms, including deep learning, and allows for the
creation of highly-customizable and context-aware conversational
systems. One of the key benefits of using Rasa is its flexibility, as it
allows for the creation of conversational systems that can be trained on
custom data and tailored to meet the specific needs of an organization.

Another popular framework for NLP is the Natural Language Toolkit
(NLTK), which provides a range of tools for tokenizing, stemming, and
tagging text in Python. Another popular framework is spaCy, which
provides similar functionality in a more streamlined and efficient
manner. These frameworks are particularly useful for prototyping NLP
applications and for exploring the underlying concepts of NLP, such as
the use of linguistic rules and statistical models.

While NLP frameworks can be very powerful, they can also be complex and
difficult to understand for those without a background in computational
linguistics or machine learning. In these cases, a simpler approach may
be to use if statements and basic string manipulation operations to
extract the desired information from the text. For example, to extract
keywords from a piece of text, one could write a function that splits
the text into words, removes stop words (such as "and" or "the"), and
returns the remaining words sorted by frequency.

In Java, known libraries available for NLP are Stanford NLP library and
the OpenNLP library. These libraries provide similar functionality to
the Python frameworks discussed above but are less popular in Google
Scholar in 2022.

## Conclusion

In conclusion, this document provides a comprehensive guide for
integrating Vosk speech recognition technology in Android applications.
The integration process is well-explained and includes instructions for
adding speech recognition models and necessary permissions to the app.
The app serves as a prototype for users to test and compare different
speech recognition models.

## References

<references />

[^1]: <https://alphacephei.com/vosk/>

[^2]: <https://github.com/tomlud123/speech_recognition_tester>

[^3]: <https://github.com/alphacep/vosk-android-demo>

[^4]: <https://alphacephei.com/vosk/android>

[^5]: <https://github.com/alphacep/vosk-android-demo>

[^6]: <https://github.com/alphacep/vosk-android-demo/tree/master/models>

[^7]: <https://github.com/tomlud123/speech_recognition_tester/tree/master/models>

[^8]: <https://alphacephei.com/vosk/>

[^9]: <https://github.com/tomlud123/speech_recognition_tester>

[^10]: <https://github.com/tomlud123/speech_recognition_tester>

[^11]: <https://github.com/tomlud123/speech_recognition_tester/releases>

[^12]: <https://github.com/alphacep/vosk-android-demo>

[^13]: <https://alphacephei.com/vosk/models>
