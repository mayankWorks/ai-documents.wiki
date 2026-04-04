
### which python3
/Library/Frameworks/Python.framework/Versions/3.14/bin/python3

### python3 --version
Python 3.14.3

### which pip3
/Library/Frameworks/Python.framework/Versions/3.14/bin/pip3

### pip3 --version
pip 25.3 from /Library/Frameworks/Python.framework/Versions/3.14/lib/python3.14/site-packages/pip (python 3.14)

### Install pip3 package (eg: requests)
```
python3 -m pip install requests
```

### pip3 list
```
Package            Version
------------------ ---------
certifi            2026.2.25
charset-normalizer 3.4.7
idna               3.11
pip                25.3
requests           2.33.1
urllib3            2.6.3
```

### run a code : 
python3 weather.py

```
import requests

print(f"this is Mayank's first python file for agent !")

# Replace 'your_api_key' with your actual OpenWeatherMap API key
api_key = '12344556778881e2559469bffc08a'
city = 'Bangalore'
url = f'https://api.openweathermap.org/data/2.5/weather?q={city}&appid={api_key}&units=metric'

response = requests.get(url)
data = response.json()

if response.status_code == 200:
    print(f"City: {data['name']}")
    print(f"Temperature: {data['main']['temp']}°C")
    print(f"Weather: {data['weather'][0]['description']}")
else:
    print("City not found or API error")
```
