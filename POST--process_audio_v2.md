# Documentation for POST /process_audio_v2 Endpoint

## Endpoint Overview
The `/process_audio_v2` endpoint is designed to process an audio file and handle related operations. This includes downloading an audio file specified by the `user_id` and `file_name`, running the LLM pipeline on the audio file URL, saving the output, and uploading the output file to a cloud storage bucket. If `file_id` is provided, the endpoint will retrieve the audio file associated with the given file ID and extract the audio file path from the file URL.

## HTTP Method
POST

## URL Structure
`/process_audio_v2?file_extension={file_extension}&user_id={user_id}&file_name={file_name}`

## Parameters
- `file_id` (str, optional): The ID of the file to be processed.
- `file_extension` (str, optional): The extension of the audio file. Defaults to `.m4a`.
- `user_id` (str, optional): The ID of the user.
- `file_name` (str, optional): The name of the file.

## Returns
A dictionary with the following keys:
- `file_id`: The ID of the processed file.
- `llama3_json_output`: The output from the LLM pipeline.

## Scenarios

1. **Both `user_id` and `file_name` are provided**: The endpoint will handle the audio file associated with the given user ID and file name. It will download and upload the audio file, and then extract the new file name and file ID.

2. **Only `file_id` is provided**: The endpoint will retrieve the audio file associated with the given file ID. It will also extract the audio file path from the file URL.

3. **Normal operation**: The endpoint will run the LLM pipeline on the audio file URL, save the output, and upload the output file to a cloud storage bucket. It will then attempt to remove the audio file and the transcript file from the local system.

4. **Exception occurs**: If an exception occurs during the execution of the endpoint, it will raise an HTTPException with status code 500 and the detail of the exception.

## Example Usage

1. **Both `user_id` and `file_name` are provided**:

```http
POST /process_audio_v2?file_extension=m4a&user_id=1&file_name=what-is-this.mp3
```
Response:
```json
{
"file_id": "file123",
"llama3_json_output": {...}
}
```

2. **Only `file_id` is provided**:

```http
POST /process_audio_v2?file_extension=m4a&file_id=file123
```
Response:
```json
{
"file_id": "file123",
"llama3_json_output": {...}
}
```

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