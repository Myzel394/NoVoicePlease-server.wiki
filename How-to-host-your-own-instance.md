## Installation

### Docker

Simply pull the image, start it and you're ready to go!

```bash
docker run myzel394/novoiceplease-server:latest
```

The exported port is `5612`, if you want to use a different port for your machine, use the `--port` argument.

```bash
docker run myzel394/novoiceplease-server:latest --port 8000:5612
```

### Manual

Setting up an own instance manually needs you [to install Python](https://www.google.com/search?hl=en&q=how%20to%20install%20python) (Python 3.8 is the recommended version. Python 3.9 won't work since Spleeter doesn't support it yet). After setting it up ([and probably adding a virtual environment](https://www.google.com/search?hl=en&q=how%20to%20setup%20a%20virtual%20environment%20in%20python)), you can follow these steps to get started:

1. Clone this repo `git clone https://github.com/Myzel394/NoVoicePlease-server.git` or download it as a zip and extract it
2. Install the requirements `pip install -r requirements.txt`
3. Run it! `uvicorn main:app --port 5612`

## Configuration

Most of the settings can be configured via environmental variables. They all must start with "NVP_".

| Variable name             	| Expected type                                       	| Default value                                                	| Description                                    	|
|---------------------------	|-----------------------------------------------------	|--------------------------------------------------------------	|------------------------------------------------	|
| NVP_OUTPUT_FOLDER         	| str / path                                          	| `"./static/output"`                                          	|                                                	|
| NVP_SEGMENTS_API_URL      	| str / url                                           	| `"https://sponsor.ajay.app/api/skipSegments"`                	| Link to [Sponsorblock's](https://sponsor.ajay.app/) segments' fetch endpoint 	|
| NVP_SEGMENTS_CATEGORIES   	| List[str] / List of categories separated with comma 	| `"sponsor,intro,outro,selfpromo,interaction,music_offtopic"` 	| The categories ([See available categories](https://github.com/ajayyy/SponsorBlock/wiki/Segment-Categories)) that should be skipped over     	|
| NVP_DEFAULT_AUDIO_QUALITY 	| int                                                 	| `320`                                                        	|                                                	|
| NVP_MIN_AUDIO_QUALITY     	| int                                                 	| `65`                                                         	|                                                	|
| NVP_MAX_AUDIO_QUALITY     	| int                                                 	| `320`                                                        	|                                                	|
| NVP_DEFAULT_SKIP_SEGMENTS 	| bool                                                	| `true`                                                       	| Whether segments should be skipped by default  	|
