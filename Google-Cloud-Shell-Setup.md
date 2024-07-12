# Auto Startup Cloud Shell Setup

This documentation outlines the steps to set up an auto startup Cloud Shell environment. The setup involves copying a bash file from a Google Cloud Storage bucket, setting the appropriate permissions, and executing it. The bash file is designed to update the system, modify `.bashrc` for persistence, and manage a specific project directory and its Docker environment.

## Prerequisites

- Access to Google Cloud Shell
- `gsutil` command-line tool installed
- Permissions to access the specified Google Cloud Storage bucket

## Steps

1. **Copy the Bash File**

   From your `$HOME` directory, use the `gsutil` command to copy the `.customize_environment` bash file from the `gs://medvoice-backend` bucket.

   ```bash
   gsutil cp gs://medvoice-backend/.customize_environment.sh $HOME/.customize_environment.sh
   ```

2. **Set Execution Permissions**

   Change the permissions of the `.customize_environment` file to make it executable.

   ```bash
   chmod +x $HOME/.customize_environment.sh
   ```

3. **Execute the Bash File**

   Run the `.customize_environment` script to start the setup process.

   ```bash
   source $HOME/.customize_environment.sh
   ```

## Content of `.customize_environment`

The script performs the following actions:

- Updates the package lists for upgrades and new package installations.
- Ensures the script itself is sourced in `~/.bashrc` for persistence across sessions.
- Checks if the `.customize_environment` file exists in the home directory, and if not, copies it there.
- Defines the bucket and directory names for the project.
- Checks if the project directory exists, and if not, copies it from the specified Google Cloud Storage bucket.
- Navigates to the project directory and runs `docker-compose` to set up the environment.

This setup ensures a reproducible and automated environment setup for your Cloud Shell, leveraging the power of Google Cloud Storage and Docker.