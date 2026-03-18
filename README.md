# Actividad Clima - n8n Flow

This n8n workflow retrieves the current weather for a specific location, processes the data, generates a user-friendly message, and sends it to a Telegram chat.

## Workflow Overview

The workflow consists of the following nodes:

1. **Schedule Trigger**  
   - Triggers the workflow at a specified interval (e.g., hourly).
   - Node ID: `276a81f8-ddef-411b-84d8-ff3f8e73fe87`

2. **Obtener Clima (HTTP Request)**  
   - Fetches the current weather data from the Open-Meteo API.
   - API URL: `https://api.open-meteo.com/v1/forecast?latitude=7.125&longitude=-73.1198&current_weather=true`
   - Node ID: `e2fa7446-b431-483c-80ea-ed06d0e7015e`

3. **Code in JavaScript**  
   - Processes the weather data and formats it into a structured object.  
   - Extracts temperature and wind speed, and creates a message like:  
     `Temperatura actual 25°C con viento de 10 km/h`
   - Node ID: `01bee8e9-c11e-44c6-b464-9423c6a41269`

4. **Message a Model (Google Gemini)**  
   - Enhances the weather message using a language model to make it more user-friendly.
   - Model: `models/gemma-3-4b-it`
   - Node ID: `cf2da159-2535-4740-9d6d-5b09e494f1d5`

5. **Send a Text Message (Telegram)**  
   - Sends the final message to a specified Telegram chat.
   - Chat ID: `1547889752`
   - Node ID: `2ab63cd2-d05b-4b8d-b7d7-945b96640d6e`

## Workflow Connections

- **Schedule Trigger** → **Obtener Clima**  
- **Obtener Clima** → **Code in JavaScript**  
- **Code in JavaScript** → **Message a Model**  
- **Message a Model** → **Send a Text Message**

## Prerequisites

1. **n8n Setup**  
   Ensure n8n is installed and running. Refer to the [n8n documentation](https://docs.n8n.io/getting-started/installation/) for setup instructions.

2. **API Credentials**  
   - **Google Gemini (PaLM)**: Add your Google Gemini API credentials in n8n.
   - **Telegram**: Add your Telegram Bot API credentials in n8n.

## How to Use

1. Import the workflow JSON file into your n8n instance.
2. Configure the `Schedule Trigger` node to set the desired interval.
3. Update the `Telegram` node with your chat ID.
4. Activate the workflow.

## Notes

- The weather data is fetched for the coordinates:  
  - Latitude: `7.125`  
  - Longitude: `-73.1198`
- You can modify the API URL in the `Obtener Clima` node to fetch weather data for a different location.

## License

This workflow is provided "as is" without warranty of any kind.