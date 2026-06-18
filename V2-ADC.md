# ADC Selection

## Overview

In cloudSmoker1, temperature measurement was performed using an ADS1015, a 12-bit I2C ADC.  In practice, this worked adequately in combination with filtering and oversampling.  However, the Ver2 upgrade review identified some ADC limitations, particularly when combined with the Ver1 high impedance thermistor and the bias strategy:
- A compressed voltage range (from the bias resistor choice)
- Lower ADC resolution

This combination resulted in reduced effective resolution at lower temperatures.

## cloudSmoker1 

### Ver1 Implementation

_ADC Selection_

|Device|Resolution|Input range|Effective step size|
|---  |---  |----  |---  |
| ADS1015  |12-bit  |~0–3.3V  |~0.8 mV  |


#### Observed Behaviour

With the selected meat probe bias resistor (9.09 kΩ), the usable voltage range was only ~0.5V.

This meant:
- Only a fraction of the ADC range was used  
- Effective resolution at low temperatures was limited  
- Quantisation effects became noticeable in some regions  


#### ADC Measurement Optimisation

To improve measurement quality, Ver1 implemented:

- Oversampling  
- Median filtering  
- Analog low-pass filtering (~16 Hz)  

While helping significantly, in hindsight, these improvements could not fully compensate for the limited dynamic range.

---


## cloudSmoker2 
### Ver2 Design Goals

For cloudSmoker2, the ADC design goals are:

- Increase effective resolution across the full temperature range, particularly lower temperatures  
- Better match ADC range to sensor output  
- Reduce reliance on aggressive filtering  
- Maintain simple integration (I2C preferred)  


## ADC Selection

### Chosen Device

ADS1115 (16-bit I2C ADC)



#### Key Improvements

| Feature | ADS1015 | ADS1115 |
|--------|--------|--------|
| Resolution | 12-bit | 16-bit |
| Step size | ~0.8 mV | ~0.125 mV |
| Dynamic range usage | Limited (Ver1) | Improved (Ver2) |


### Practical Impact

With improved bias resistor selection (~150 kΩ) and ADS1115:

- Larger usable voltage span (~1.7V vs ~0.5V)  
- Higher resolution per °C  
- Reduced quantisation error  
- Smoother readings without excessive filtering  



### Resolution Comparison

Approximate effective resolution:

| Configuration | Counts per °C (low temp) |
|--------------|--------------------------|
| Ver1 (9k + ADS1015) | ~5–10 |
| Ver2 (150k + ADS1115) | ~40–80 |
| Ver2 + PGA | ~100–300 |
=---

### Programmable Gain Amplifier (PGA)

The ADS1115 includes a programmable gain amplifier which allows the input range to be reduced.  The PGA was not utilised in the Ver1 design.

### Benefits

The entire point of optimising the bias resistor is that the thermistor performance curve is not linear but "S shaped" where resolution is reduced away from the optimal bias resistor point.  This alone makes a good argument for PGA implementation on measurement shoulders.  Selective employment of the PGA should lead to:
- Increased resolution when measuring lower voltages  
- Better utilisation of ADC range  



### Considerations

- Gain switching introduces complexity  
- Requires careful handling to avoid instability  
- Adds firmware overhead  



### Design Decision

Althugh considered optional, PGA will be employed in cloudSmoker2.

The combination of:
- Improved bias resistor selection  
- Higher native resolution  

already provides sufficient performance for the application.

---

## Channel Configuration

Each ADS1115 provides 4 input channels.

Planned usage:

- 4 × thermistor probes (via 2 ADCs)  
- 1 × battery voltage measurement  

This allows clean separation and avoids multiplexing complexity within a single device.

---

## Filtering Strategy

Ver1 filtering approach is retained:

- Analog low-pass filter (~10–20 Hz)  
- Oversampling  
- Median filtering  

The ADS1115 also provides internal digital filtering, further improving stability.  As a consequence, the ADC should no longer be the primary limitation in the measurement system where performance is now dominated 
- Thermistor characteristics  
- Bias resistor selection  
- Analog signal integrity  



Upgrading the ADC from the 12-bit ADS1015 to a 16-bit ADS1115 provides a meaningful improvement:

- Higher resolution  
- Better utilisation of sensor output  
- Reduced need for aggressive filtering  

Combined with the revised thermistor bias strategy, this results in a significantly more capable and balanced measurement system.

## ADC Pinout

Pinout for U6 (ADS1115IRUGR):

| Pin number | Pin name  | Pin net      |
|:------------:|-----------|--------------|
| 10| SCL| I2C\_SCL\_5V|
| 9          | SDA       | I2C\_SDA\_5V |
| 8          | VDD       | +5V          |
| 7          | AIN3      | MEAT3        |
| 6          | AIN2      | MEAT2        |
| 5          | AIN1      | MEAT1        |
| 4          | AIN0      | PIT          |
| 3          | GND       | GND          |
| 2          | ALERT/RDY | NC           |
| 1          | ADDR      | GND          |



