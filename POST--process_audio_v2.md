# Documentation for POST /process_audio_v2 Endpoint

## Endpoint Overview
The `/process_audio_v2` endpoint is designed to process an audio file, convert it into text, and upload the resulting file to a cloud storage bucket. This is achieved by downloading an audio file specified by the `user_id` and `file_name`, converting the audio into text, and then uploading the output file to a cloud storage bucket.

## HTTP Method
POST

## URL Structure
`/process_audio_v2?user_id={user_id}&file_name={file_name}`

## Request Parameters
- `user_id` (query parameter, required): A string that represents the unique identifier of the user.
- `file_name` (query parameter, required): A string that represents the name of the file to be processed.

## Response Structure
The response is a JSON object with the following properties:
- `file_id` (string): The file ID.
- `llama3_json_output` (dict): a medical JSON format

## Full JSON Response:
```json
 {
    "patient_name": {
    "type": "string"
    },
    "patient_age": {
    "type": "integer"
    },
    "patient_gender": {
    "type": "string"
    },
    "medical_diagnosis": {
    "type": "array",
    "items": {
        "type": "object",
        "properties": {
        "name": {
            "type": "string"
        }
        },
        "required": ["name"]
    }
    },
    "medical_treatment": {
    "type": "array",
    "items": {
        "type": "object",
        "properties": {
        "name": {
            "type": "string"
        },
        "prescription": {
            "type": "string"
        }
        },
        "required": ["name", "prescription"]
    }
    },
    "health_vital": {
    "type": "array",
    "items": {
        "type": "object",
        "properties": {
        "status": {
            "type": "string"
        },
        "value": {
            "type": "string"
        },
        "units": {
            "type": "string"
        }
        },
        "required": ["status"]
    }
}
```

## Error Handling
In case of an error during the request processing, the endpoint will return a response with a status code of 500. The response body will contain a `detail` property that includes a string describing the error.

## Example Usage
### Request
```http
POST /process_audio_v2?user_id=test_user&file_name=test_file
```
### Response
```json
{
"file_id": "someFileID",
"llama3_json_output": 
  {
    "patient_name": "",
    "patient_age": null,
    "patient_gender": "",
    "medical_diagnosis": [],
    "medical_treatment": [],
    "health_vital": []
  }
}
```