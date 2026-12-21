#CST1510_CW2 AI
<Built to give information about COVID-19, the app turns the fetched API data into an interactive dashboard with sign-in protection. A built-in AI assistant lets users chat about information in the data.>
**Data:** <COVID-19 country statistics fetched from the disease.sh API (`https://disease.sh/v3/covid-19/countries`) into `DATA/raw.csv`, then loaded into `DATA/app.db`>
## Run it

```
python -m pip install -r requirements.txt
python fetch_data.py        # get the data from the API
python load_data.py         # put it in the database
streamlit run main.py       # start the app
```