name: Ampol Weather API Tests

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  run-postman-tests:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Install Newman
        run: npm install -g newman

      - name: Run Postman Collection
        run: |
          newman run Ampol_QA_Test.postman_collection.json \
            --env-var "base_url=https://api.weatherapi.com/v1" \
            --env-var "api_key=${{ secrets.WEATHER_API_KEY }}" \
            --env-var "temperature_celsius="
