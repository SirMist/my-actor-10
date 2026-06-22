[My Actor 10](https://apify.com/moving_beacon-owner1/my-actor-10?fpr=data)

# Airbnb Data Scraper using Apify

This project is an Apify actor designed to scrape data from Airbnb property listings, including availability, pricing, and other details, over a given date range. The actor uses dynamic parameters for flexibility and stores the extracted data in Apify's dataset or a CSV file.

---

## Features

- **Dynamic Date Range**: Automatically generates check-in and check-out dates for the specified number of days.
- **Recursive JSON Parsing**: Extracts all paths and values from the JSON responses for comprehensive data collection.
- **Data Storage**: Pushes the extracted data to the Apify dataset or saves it locally as a CSV.
- **Configurable Inputs**: Accepts various input parameters like URLs, stay duration, number of guests, and more.

---

## Input Schema

The script accepts the following inputs via Apify:

| Parameter | Description | Example Value |
| --- | --- | --- |
| `startUrls` | List of Airbnb listing URLs to scrape. | `[{ "url": "https://www.airbnb.com/rooms/12345" }]` |
| `checkInDate` | Starting date for the scraping. | `"2024-11-21"` |
| `Stay_Days` | Duration of each stay in days. | `1` |
| `numberOfDays` | Total number of days to scrape data for. | `60` |
| `adults` | Number of adults for the booking. | `2` |
| `children` | Number of children for the booking. | `0` |
| `pets` | Indicates if pets are included in the booking. | `0` |

---

## How It Works

1. **Dynamic Date Generator**:

- Generates check-in and check-out dates based on the input `checkInDate`, `Stay_Days`, and `numberOfDays`.
2. **Request Construction**:

- Encodes the Airbnb room ID in Base64 format.
- Constructs GraphQL API requests with dynamically populated variables.
3. **Data Collection**:

- Sends GET requests to Airbnb's API for each listing and date range.
- Extracts data paths and values using recursive JSON parsing.
4. **Data Storage**:

- Pushes the extracted data to the Apify dataset for further use.
- Optionally saves data locally as a CSV file.

---

## Output

The script outputs a dataset with the following fields:

| Field | Description |
| --- | --- |
| `Check-In Date` | The generated check-in date. |
| `Check-Out Date` | The corresponding check-out date. |
| `Path` | JSON path of the extracted data. |
| `Value` | Value at the extracted JSON path. |

---

## Example Input

```
{
  "startUrls": [
    { "url": "https://www.airbnb.com/rooms/12345" },
    { "url": "https://www.airbnb.com/rooms/67890" }
  ],
  "checkInDate": "2024-11-21",
  "Stay_Days": 1,
  "numberOfDays": 10,
  "adults": "2",
  "children": "0",
  "pets": "0"
}
```

---

## Logs

The script logs progress and errors to the console, including:

- Current URL and date range being processed.
- Any errors encountered during requests or data parsing.

---