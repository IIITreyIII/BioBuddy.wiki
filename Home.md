
![biobuddy](https://github.com/IIITreyIII/BioBuddy/assets/132967114/2a47c588-ac45-467a-ada8-832cf0b6669f)


# BioBuddy

BioBuddy is an advanced, interactive plant monitoring system designed with both the avid gardener and the casual plant enthusiast in mind. This intuitive GUI combined with a precise sensor system provides a user-friendly and informative platform to aid in the cultivation and care of plants.

## Key Features

Environmental Monitoring: BioBuddy collects data on temperature, humidity, and pressure to help users understand the current atmospheric conditions affecting their plants. 

Soil Moisture Levels: The system uses RPI soil moisture sensors that provide feedback on the water content in the soil, helping to determine when it's time to water your plants. Each sensor can be assigned a plant for labeling purposes.

Multiple Plant Profiles: The plants.py file uses Python OOP to define classes for plants. Users can add plants here and each plant requires and image, min and max temperature and humidity values, and a description. The min and max values cooperate with the progress bars and they will reflect the current values to the max.

Calendar with Notes: BioBuddy incorporates a calendar that allows users to keep notes on plant care activities, reminders for watering, fertilizing, or any other tasks related to plant maintenance. All data is saved into a json file and can be used on application reload.



