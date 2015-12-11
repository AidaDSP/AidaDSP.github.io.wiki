# Aida DSP API Overview 

**NOTE**: API discussed above are subject of change since this article. 

Aida DSP API is an _**open source software library**_ for **Arduino** and **Energia**. 
The purpose of this API is to free the developer from the inherent complexity of parameters
load into Sigma DSP devices, so it is composed by a _**low level**_ and a _**high level**_.

![Aida DSP API Hierarchy](https://github.com/AidaDSP/AidaDSP/blob/master/Images/AidaDSPLibraryHierarchy.png)

The low level is responsable of implementing communication with DSP on I2C bus:

```
void float_to_fixed(float value, uint8_t *buffer);
void AIDA_WRITE_REGISTER(uint8_t dspAddress, uint16_t address, uint8_t length, uint8_t *data);
void AIDA_WRITE_REGISTER_BLOCK(uint8_t dspAddress, uint16_t address, uint16_t length, const uint8_t *data);
void AIDA_WRITE_VALUE(uint8_t dspAddress, uint16_t address, float value);
void AIDA_SAFELOAD_WRITE_REGISTER(uint8_t dspAddress, uint16_t address, boolean finish, uint8_t *data);
void AIDA_SAFELOAD_WRITE_VALUE(uint8_t dspAddress, uint16_t address, boolean finish, float value);
void AIDA_SW_SAFELOAD_WRITE_REGISTER(uint8_t dspAddress, uint16_t address, uint8_t nvalues, uint8_t *data);
void AIDA_SW_SAFELOAD_WRITE_VALUE(uint8_t dspAddress, uint16_t address, uint8_t nvalues, float value);
void AIDA_SW_SAFELOAD_WRITE_VALUES(uint8_t dspAddress, uint16_t address, uint8_t nvalues, float *values);
void AIDA_READ_REGISTER(uint8_t dspAddress, uint16_t address, uint8_t length, uint8_t *data);
```

various functions are available on the low level to _**write**_ / _**read**_ every memory area of Sigma DSP device.
These functions are used by the high level which communicates directly with Sigma Studio Blocks: the developer
can use high level functions to set a _DC value_, read _audio signal level_ with a _readback_ cell, change the _frequency_ of a _tone source_ or change complex parameters of a _parametric equalizer_.

From developer point of view these functions match Sigma Studio Blocks available in the program:

```
void gainCell(uint8_t dspAddress, uint16_t address, float value);
void MasterVolumeMono(uint8_t dspAddress, uint16_t address, float value);
void MasterVolumeStereo(uint8_t dspAddress, uint16_t address, float value);
void EQ1stOrd(uint8_t dspAddress, uint16_t address, equalizer_t* equalizer);
void EQ2ndOrd(uint8_t dspAddress, uint16_t address, equalizer_t* equalizer);
void ToneControl(uint8_t dspAddress, uint16_t address, toneCtrl_t* toneCtrl);
void StateVariable(uint8_t dspAddress, uint16_t address, float frequency, float q);
void CompressorRMS(uint8_t dspAddress, uint16_t address, compressor_t* compressor);
void CompressorPeak(uint8_t dspAddress, uint16_t address, compressor_t* compressor);   
void readBack(uint8_t dspAddress, uint16_t address, uint16_t capturecount, float *value);
void mux(uint8_t dspAddress, uint16_t address, uint8_t select, uint8_t nchannels);
void muxnoiseless(uint8_t dspAddress, uint16_t address, uint8_t select);
void hard_clip(uint8_t dspAddress, uint16_t address, float th_high, float th_low);
void soft_clip(uint8_t dspAddress, uint16_t address, float alpha);
void dc_source(uint8_t dspAddress, uint16_t address, float value);
void sine_source(uint8_t dspAddress, uint16_t address, float frequency);
void sawtooth_source(uint8_t dspAddress, uint16_t address, float frequency);
void square_source(uint8_t dspAddress, uint16_t address, float frequency);
void triangle_source(uint8_t dspAddress, uint16_t address, float frequency);
```







 

 