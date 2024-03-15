Quizzes can be loaded from JSON files. These JSON files can be located at a URL or on your local filesystem.

A JSON file has the following format:

```json
{
  "title": "The quiz title",
  "questions": [...]
}
```

The `title` property is a string that doesn't support any formatting.

The `questions` property is an array of objects, where each object is the corresponding object of a [question type](https://github.com/Trigary/quiz-presenter/wiki/Question-types). The array can contain questions of various question types at once: heterogeneous arrays are supported. The array must contain at least one element.

An example quiz can be found in the [example-quiz.json](https://raw.githubusercontent.com/Trigary/quiz-presenter/master/example-quiz.json) file.