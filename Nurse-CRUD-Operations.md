# API Documentation for Nurse CRUD Operations

**Base URL**: `https://medvoice-fastapi.ngrok.dev/nurses`

## Endpoints

### 1. Get All Nurses

**Endpoint**: `GET /nurses`

**Description**: Retrieve a list of all nurses.

**Request**:
- Method: `GET`
- URL: `https://medvoice-fastapi.ngrok.dev/nurses`
- Headers: None

**Response**:
- Status: `200 OK`
- Body: JSON array of nurses
  ```json
  [
    {
      "id": 1,
      "name": "John Doe",
      "email": "john.doe@example.com"
    },
    {
      "id": 2,
      "name": "Jane Smith",
      "email": "jane.smith@example.com"
    }
  ]
  ```

**Flutter/Dart Code**:

```dart
import 'dart:convert';
import 'package:http/http.dart' as http;

Future<List<dynamic>> fetchNurses() async {
  final response = await http.get('https://medvoice-fastapi.ngrok.dev/nurses');
  if (response.statusCode == 200) {
    return json.decode(response.body);
  } else {
    throw Exception('Failed to load nurses');
  }
}
```

### 2. Get a Nurse by ID

**Endpoint**: `GET /nurses/{nurse_id}`

**Description**: Retrieve details of a specific nurse by their ID.

**Request**:
- Method: `GET`
- URL: `https://medvoice-fastapi.ngrok.dev/nurses/{nurse_id}`
- Headers: None
- Path Parameters:
  - `nurse_id` (integer): The ID of the nurse to retrieve.

**Response**:
- Status: `200 OK`
- Body: JSON object of the nurse
  ```json
  {
    "id": 1,
    "name": "John Doe",
    "email": "john.doe@example.com"
  }
  ```
- Status: `404 Not Found` if the nurse does not exist.

**Flutter/Dart Code**:

```dart
Future<Map<String, dynamic>> fetchNurseById(int id) async {
  final response = await http.get('https://medvoice-fastapi.ngrok.dev/nurses/$id');
  if (response.statusCode == 200) {
    return json.decode(response.body);
  } else {
    throw Exception('Failed to load nurse');
  }
}
```

### 3. Create a New Nurse

**Endpoint**: `POST /nurses`

**Description**: Create a new nurse.

**Request**:
- Method: `POST`
- URL: `https://medvoice-fastapi.ngrok.dev/nurses`
- Headers:
  - `Content-Type: application/json`
- Body: JSON object of the nurse to create
  ```json
  {
    "name": "John Doe",
    "email": "john.doe@example.com",
    "password": "password123"
  }
  ```

**Response**:
- Status: `201 Created`
- Body: JSON object of the created nurse
  ```json
  {
    "id": 1,
    "name": "John Doe",
    "email": "john.doe@example.com"
  }
  ```
- Status: `400 Bad Request` if the email is already registered.

**Flutter/Dart Code**:

```dart
Future<void> createNurse(String name, String email, String password) async {
  final response = await http.post(
    'https://medvoice-fastapi.ngrok.dev/nurses',
    headers: <String, String>{
      'Content-Type': 'application/json; charset=UTF-8',
    },
    body: jsonEncode(<String, String>{
      'name': name,
      'email': email,
      'password': password,
    }),
  );
  if (response.statusCode == 201) {
    print('Nurse created');
  } else {
    throw Exception('Failed to create nurse');
  }
}
```

### 4. Update a Nurse

**Endpoint**: `PUT /nurses/{nurse_id}`

**Description**: Update details of an existing nurse.

**Request**:
- Method: `PUT`
- URL: `https://medvoice-fastapi.ngrok.dev/nurses/{nurse_id}`
- Headers:
  - `Content-Type: application/json`
- Path Parameters:
  - `nurse_id` (integer): The ID of the nurse to update.
- Body: JSON object of the nurse with updated details
  ```json
  {
    "name": "John Doe",
    "email": "john.doe@example.com",
    "password": "newpassword123"
  }
  ```

**Response**:
- Status: `200 OK`
- Body: JSON object of the updated nurse
  ```json
  {
    "id": 1,
    "name": "John Doe",
    "email": "john.doe@example.com"
  }
  ```
- Status: `404 Not Found` if the nurse does not exist.

**Flutter/Dart Code**:

```dart
Future<void> updateNurse(int id, String name, String email, String password) async {
  final response = await http.put(
    'https://medvoice-fastapi.ngrok.dev/nurses/$id',
    headers: <String, String>{
      'Content-Type': 'application/json; charset=UTF-8',
    },
    body: jsonEncode(<String, String>{
      'name': name,
      'email': email,
      'password': password,
    }),
  );
  if (response.statusCode == 200) {
    print('Nurse updated');
  } else {
    throw Exception('Failed to update nurse');
  }
}
```

### 5. Delete a Nurse

**Endpoint**: `DELETE /nurses/{nurse_id}`

**Description**: Delete an existing nurse.

**Request**:
- Method: `DELETE`
- URL: `https://medvoice-fastapi.ngrok.dev/nurses/{nurse_id}`
- Headers: None
- Path Parameters:
  - `nurse_id` (integer): The ID of the nurse to delete.

**Response**:
- Status: `200 OK`
- Body: JSON object of the deleted nurse
  ```json
  {
    "id": 1,
    "name": "John Doe",
    "email": "john.doe@example.com"
  }
  ```
- Status: `404 Not Found` if the nurse does not exist.

**Flutter/Dart Code**:

```dart
Future<void> deleteNurse(int id) async {
  final response = await http.delete(
    'https://medvoice-fastapi.ngrok.dev/nurses/$id',
  );
  if (response.statusCode == 200) {
    print('Nurse deleted');
  } else {
    throw Exception('Failed to delete nurse');
  }
}
```
