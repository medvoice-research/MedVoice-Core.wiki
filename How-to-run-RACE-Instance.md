# Instructions for Running the Server

After you have SSH'ed to the RACE Instance, on the terminal, run the following commands:

1. **Change directory to /MedVoice-FastAPI**
    ```sh
    cd ~/MedVoice-FastAPI
    ```

2. **Activate the virtual environment**
    ```sh
    source venv/bin/activate
    ```

3. **Checkout to the `MVC-131-race` branch**
    ```sh
    git checkout MVC-131-race
    ```

3. **Run the server**
    ```sh
    poe compose2
    ```
