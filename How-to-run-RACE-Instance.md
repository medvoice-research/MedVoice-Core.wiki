# Instructions for Running the Server

After you have SSH'ed to the RACE Instance, on the terminal, run the following commands:

1. **Change directory to /MedVoice-FastAPI**
    ```sh
    cd ~/MedVoice-FastAPI
    ```

2. **Activate the virtual environment**
    ```sh
    make setup
    ```

3. **Run the server**
    ```sh
    poe compose2
    ```
