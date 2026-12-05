```
curl -O https://raw.githubusercontent.com/PerkVerse/google-cloud-arcade/refs/heads/main/SKILL%20BADGES%20/Configure%20Service%20Accounts%20and%20IAM%20Roles%20for%20Google%20Cloud/chlenge.sh &&
chmod +x chlenge.sh &&
./chlenge.sh
```

```
sudo apt-get update
```

```
sudo apt-get install -y git python3-pip python3-venv
```
```
python3 -m venv myvenv
```
```
source myvenv/bin/activate
```
```
pip3 install google-cloud-bigquery pyarrow pandas db-dtypes
```
```
cat << 'EOF' > query.py
from google.auth import compute_engine
from google.cloud import bigquery
credentials = compute_engine.Credentials(
    service_account_email='bigquery-qwiklab@qwiklabs-gcp-02-75d68878dd5c.iam.gserviceaccount.com')
query = '''
SELECT name, SUM(number) as total_people
FROM `bigquery-public-data.usa_names.usa_1910_2013`
WHERE state = 'TX'
GROUP BY name, state
ORDER BY total_people DESC
LIMIT 20
'''
client = bigquery.Client(
    project='qwiklabs-gcp-02-75d68878dd5c',
    credentials=credentials)
print(client.query(query).to_dataframe())
EOF
```
```
python3 query.py
```
