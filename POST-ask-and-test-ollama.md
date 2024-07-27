# `/ask` and `/test/ollama` Endpoint Documentation

## Overview

The `/ask` endpoint is designed to provide answers to questions related to COVID-19, utilizing a sophisticated retrieval-augmented generation system for accurate and current information. This document is intended for frontend developers, specifically those working with Flutter/Dart, to illustrate how to interact with the `/ask` endpoint.

## Endpoint Details

- **URL**: `/ask` (or `/test/ollama`)
- **Method**: `POST`
- **Base URL**: `http://localhost:8000` (for development) - This will vary based on the deployment environment of the backend service.

## Request Structure

The request to this endpoint is a `POST` request with a JSON body containing the question.

### Request Body

- *question*: The question you want to ask.
- *source_type*: The type of source to retrieve the answer from. Can be either "pdf" or "json".

### Request Body Example

```json
{
  "question": "What is COVID-19?",
  "source_type": "json"
}
```

## Flutter/Dart Request Example

Below is an example of how to make a `POST` request to the `/ask` endpoint using Dart's `http` package in a Flutter application:

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

Future<void> askQuestion(String question) async {
  final url = Uri.parse('http://localhost:8000/ask');
  final response = await http.post(
    url,
    headers: <String, String>{
      'Content-Type': 'application/json; charset=UTF-8',
    },
    body: jsonEncode(<String, String>{
      'question': question,
      'source_type': "json",
    }),
  );

  if (response.statusCode == 200) {
    final data = jsonDecode(response.body);
    print("Answer: ${data['answer']}");
  } else {
    print('Failed to load answer');
  }
}
```

## Response Structure

The response will be a JSON object containing the answer to the provided question.

- **Response Type**: `application/json`
- **Response Structure**:
  - `answer`: (String) The answer to the question.

### Response Example

```json
{
  "answer": "COVID-19 is an infectious disease caused by the SARS-CoV-2 virus."
}
```

## Error Handling

In case of an error (e.g., invalid request body or server issues), the endpoint will return an HTTP error status code along with a JSON object containing the error details.

- **Error Response Structure**:
  - `detail`: (String) A message describing the error.

## Usage Notes

- Ensure that the request body is properly formatted as JSON.
- The endpoint is designed for efficiency, but response times can vary based on the complexity of the question and server load.
- Use the endpoint responsibly to maintain server performance and ensure fair access for all users.