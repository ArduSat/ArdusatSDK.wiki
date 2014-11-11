The SensorSDK provides multiple structures for handling data coming from the sensors. Each structure corresponds to a physical quantity you can measure with the SensorSDK. The SDK provides high level functions for obtaining values from the sensors, using these predefined structures.

In this document you will learn what structure to use, and how to obtain values from the SDK using these structures.

## One data structure for each physical quantity

The table below gives the list of the existing structures, and examples of the sensors providing these quantities. 

| Name in C | Description | Sensors |
|---|:--|---|
| `acceleration_t` | **Acceleration** : along the three axis X, Y and Z | 9DOF IMU |
| `orientation_t` | **Orientation** : three angles ROLL, PITCH, HEADING in degrees | 9DOF IMU |
| `temperature_t` | **Temperature** : ambiant temperature in celsius, or the infrared temperature of a distant object. | TMP102, MLX90614 |
| `luminosity_t` | **Luminosity** : for instance the ambiant light in lux | TSL2561, TSL2591 |
| `uvlight_t` | **UV Light** : used for UV index | SI1145 |

In order to create such a structure, capable of containing the values you want to manipulate, you need to instantiate (declare) a structure in your code, with a variable name of your choice. For instance, with a line such as 

```
temperature_t tmp;
```

to instantiate a structure for temperature values, using the structure type `temperature_t` and using the variable name `tmp`.


## Obtaining physical quantities from the SDK

Each of the physical quantities can be obtained using specific sensors. For instance, as specified in the table above, both sensors TMP102 or MLX90614 provide a temperature, under the form of a `temperature_t` structure in C.

In the SDK, you will find high level functions for obtaining these values from the available sensors.

Here is a C formatted declaration of these functions : 

```
void readTemperature(temperature_t * temp);
void readInfraredTemperature(temperature_t * temp);
void readLuminosity(luminosity_t * lum);
void readUVLight(uvlight_t * uv);
void readAcceleration(acceleration_t * accel);
void readOrientation(orientation_t * orient);
```

It means that each of these functions need to be given a pointer to a structure of a specific type, and returns no value. In fact, the value measures by the sensor will be put into the structure you provide, filling the content with data. So you need first to instantiate a structure, then provide its address to the function. In your arduino sketch, it will be written this way :
 
```
temperature_t tmp;
readTemperature(&tmp);
```

The second line is calling the function `readTemperature`, providing it with a pointer to your structure `tmp`.
 
## Using fields of the data structures to obtain your data

These structures are formatted in C, they have fields. Using these fields you can access the exact value you want to obtain from the sensor. Here is the list of the fields you can have access to, in each of the structures.

| Name in C | Fields |
|---|:--|
| `acceleration_t` | three fields `x` `y` `z` one for each direction of the acceleration vector |
| `orientation_t` | three fields `roll`, `pitch`, `heading` for each axis of rotation |
| `temperature_t` | one single field `t` |
| `luminosity_t` | one single field `lux` |
| `uvlight_t` | one single field `uv` |

You can access these fields in C using the `->` symbol. For instance, in order to obtain temperature values from the TMP102, you will use the following code : 

```
temperature_t tmp;
readTemperature(&tmp);
Serial.print(tmp->t);
```

You can find this code in the **example sketch called "temperature"**. It instantiates a structure of type  `temperature_t` using variable name `tmp` (first line), then it fills this structure with temperature values obtained from the temperature sensor (second line), then it prints out (on the Serial port) the value contained in the field `tmp->t`.