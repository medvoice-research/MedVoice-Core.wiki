# Documentation for GET /get_transcript/{file_id}/{file_extension} Endpoint

## Endpoint Overview
The `/get_transcript/{file_id}/{file_extension}` endpoint is designed to retrieve the transcript file with a specified `file_id` and `file_extension` from a cloud storage bucket.

## HTTP Method
GET

## URL Structure
`/get_transcript/{file_id}/{file_extension}`

## Path Parameters
- `file_id` (required): A string that represents the unique identifier of the file.
- `file_extension` (required): A string that represents the extension of the file.

## Functionality
This endpoint retrieves the transcript file with the specified `file_id` and `file_extension` from a cloud storage bucket. It iterates over the blobs in the bucket to find the one that contains the `file_id` in its name and has the correct file extension. If such a blob is found, it returns the public URL of the blob.

### Responses:

- `200 OK`: The request was successful. The response body contains the transcript of the file. If the file extension is `.json`, the transcript is a JSON object. If the file extension is `.txt`, the transcript is a string in the format `{"transcript": transcript_text}`.
- `400 Bad Request`: The request was invalid. This usually happens if the file extension is not `txt` or `json`.
- `500 Internal Server Error`: There was an error processing the request. The response body contains a message with the details of the error.


---

### Example Request for .json:

```
GET /get_transcript/123456/json
```

### Example Response for .json:

```json
{
  "patient_name": "",
  "patient_age": null,
  "patient_gender": "",
  "medical_diagnosis": [],
  "medical_treatment": [],
  "health_vital": []
}
```

---

### Example Request for .txt:

```
GET /get_transcript/123456/txt
```

### Example Response for .txt:

```json
{
  "transcript": "This is the transcript of the file."
}
```

---

### Example Request for Not Found:

```
GET /get_transcript/999999/json
```

### Example Response for Not Found:

```json
{
  "message": "No file found with ID 999999 and extension .json"
}
```