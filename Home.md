# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`BCMInitException`](#classBCMInitException) | 
`class `[`DAC8532`](#classDAC8532) | [DAC8532](#classDAC8532) library for RaspberryPi.
`struct `[`DAC8532::Bits`](#structDAC8532_1_1Bits) | Structure containing bits for easy flag calculation.
`struct `[`DAC8532::ChannelInfo`](#structDAC8532_1_1ChannelInfo) | Structure containing information (voltage and power down mode) for channel.

# class `BCMInitException` {#classBCMInitException}

```
class BCMInitException
  : public exception
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public virtual  `[`~BCMInitException`](#classBCMInitException_1a1df16a14f04d0e29ef7b7ed2e2f14a11)`() = default` | 
`public inline virtual const char * `[`what`](#classBCMInitException_1a1f234cce09f19972a1baf48e72fcb76e)`() const noexcept` | 

## Members

#### `public virtual  `[`~BCMInitException`](#classBCMInitException_1a1df16a14f04d0e29ef7b7ed2e2f14a11)`() = default` {#classBCMInitException_1a1df16a14f04d0e29ef7b7ed2e2f14a11}

#### `public inline virtual const char * `[`what`](#classBCMInitException_1a1f234cce09f19972a1baf48e72fcb76e)`() const noexcept` {#classBCMInitException_1a1f234cce09f19972a1baf48e72fcb76e}

# class `DAC8532` {#classDAC8532}

[DAC8532](#classDAC8532) library for RaspberryPi.

This library allows to easely use [DAC8532](#classDAC8532). I/O is based on BCM2835 library, it should work well on any RPi and microcomputer with this chip (or BCM2836 and BCM2837) The library have to be installed separately, source is available here: [http://www.airspayce.com/mikem/bcm2835/](http://www.airspayce.com/mikem/bcm2835/)

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`DAC8532`](#classDAC8532_1a8658e5ad24c1e5aed7f3aaeeec24e021)`(uint8_t chip_select,double reference_voltage)` | Constructor.
`public void `[`initialize`](#classDAC8532_1a7188a72777b047e63400eed896d975ba)`(uint16_t clock_divider)` | Function initializing the DAC - have to be called BEFORE any operations. Can throw [BCMInitException](#classBCMInitException).
`public void `[`set_reference_voltage`](#classDAC8532_1aca62405d0d0c880f4c4300b9a49eb7ec)`(double reference_voltage)` | Set reference voltage for DAC.
`public double `[`reference_voltage`](#classDAC8532_1a6117d53e218fe5776cc715be38743109)`() const` | Get reference voltage of DAC.
`public void `[`write_voltage`](#classDAC8532_1ac779cbdaf30f3267f8aefde414185774)`(`[`Channel`](#classDAC8532_1a9247eea0fc5348cf9f1d70e826882253)` channel,double voltage)` | Set voltage on selected channel. Ensure that channel is not in power down mode if you want to see results.
`public `[`ChannelInfo`](#structDAC8532_1_1ChannelInfo)` `[`get_channel_info`](#classDAC8532_1a92e0ee19917c35eee75e6fab5560ea4d)`(`[`Channel`](#classDAC8532_1a9247eea0fc5348cf9f1d70e826882253)` channel) const` | Gets information about channel.
`public void `[`set_power_down_mode`](#classDAC8532_1af1e2cc8dc03b3ea2662e261660076384)`(`[`Channel`](#classDAC8532_1a9247eea0fc5348cf9f1d70e826882253)` channel,`[`PowerDownMode`](#classDAC8532_1a9ac110d04f053af183a16a2b6a676f9f)` power_down_mode)` | Sets power down mode for channel.
`public bool `[`cleanup`](#classDAC8532_1af0926c545f2514785832b65fb7ff2633)`() const` | Closes SPI and GPIO. Warning - use this only ONCE at the END of program. Remember to not use GPIO/SPI anymore after this call, or re-open it before doing so. In case of using multiple libs which use BCM, just manually close GPIO, SPI and other stuff you used.
`enum `[`Channel`](#classDAC8532_1a9247eea0fc5348cf9f1d70e826882253) | Enumeration for channel used.
`enum `[`PowerDownMode`](#classDAC8532_1a9ac110d04f053af183a16a2b6a676f9f) | Enumeration for setting power mode.

## Members

#### `public  `[`DAC8532`](#classDAC8532_1a8658e5ad24c1e5aed7f3aaeeec24e021)`(uint8_t chip_select,double reference_voltage)` {#classDAC8532_1a8658e5ad24c1e5aed7f3aaeeec24e021}

Constructor.

#### Parameters
* `chip_select` DAC chip select pin 

* `reference_voltage` Reference voltage of DAC (5V by default)

#### `public void `[`initialize`](#classDAC8532_1a7188a72777b047e63400eed896d975ba)`(uint16_t clock_divider)` {#classDAC8532_1a7188a72777b047e63400eed896d975ba}

Function initializing the DAC - have to be called BEFORE any operations. Can throw [BCMInitException](#classBCMInitException).

#### Parameters
* `clock_divider` clock divider for SPI bus. 8 is a safe value, bus will run at 15.625MHz under RPi2 and 25MHz under RPi3 with this divider. For detailed info, look here: [http://www.airspayce.com/mikem/bcm2835/group__constants.html#gaf2e0ca069b8caef24602a02e8a00884e](http://www.airspayce.com/mikem/bcm2835/group__constants.html#gaf2e0ca069b8caef24602a02e8a00884e)

#### `public void `[`set_reference_voltage`](#classDAC8532_1aca62405d0d0c880f4c4300b9a49eb7ec)`(double reference_voltage)` {#classDAC8532_1aca62405d0d0c880f4c4300b9a49eb7ec}

Set reference voltage for DAC.

#### Parameters
* `reference_voltage` reference voltage

#### `public double `[`reference_voltage`](#classDAC8532_1a6117d53e218fe5776cc715be38743109)`() const` {#classDAC8532_1a6117d53e218fe5776cc715be38743109}

Get reference voltage of DAC.

#### Returns
Reference voltage

#### `public void `[`write_voltage`](#classDAC8532_1ac779cbdaf30f3267f8aefde414185774)`(`[`Channel`](#classDAC8532_1a9247eea0fc5348cf9f1d70e826882253)` channel,double voltage)` {#classDAC8532_1ac779cbdaf30f3267f8aefde414185774}

Set voltage on selected channel. Ensure that channel is not in power down mode if you want to see results.

#### Parameters
* `channel` which channel you are writing 

* `voltage` voltage to be set

#### `public `[`ChannelInfo`](#structDAC8532_1_1ChannelInfo)` `[`get_channel_info`](#classDAC8532_1a92e0ee19917c35eee75e6fab5560ea4d)`(`[`Channel`](#classDAC8532_1a9247eea0fc5348cf9f1d70e826882253)` channel) const` {#classDAC8532_1a92e0ee19917c35eee75e6fab5560ea4d}

Gets information about channel.

#### Parameters
* `channel` which channel you want info about 

#### Returns
[ChannelInfo](#structDAC8532_1_1ChannelInfo) structure containing the channel data

#### `public void `[`set_power_down_mode`](#classDAC8532_1af1e2cc8dc03b3ea2662e261660076384)`(`[`Channel`](#classDAC8532_1a9247eea0fc5348cf9f1d70e826882253)` channel,`[`PowerDownMode`](#classDAC8532_1a9ac110d04f053af183a16a2b6a676f9f)` power_down_mode)` {#classDAC8532_1af1e2cc8dc03b3ea2662e261660076384}

Sets power down mode for channel.

#### Parameters
* `channel` channel to modify 

* `power_down_mode` power down mode to be set

#### `public bool `[`cleanup`](#classDAC8532_1af0926c545f2514785832b65fb7ff2633)`() const` {#classDAC8532_1af0926c545f2514785832b65fb7ff2633}

Closes SPI and GPIO. Warning - use this only ONCE at the END of program. Remember to not use GPIO/SPI anymore after this call, or re-open it before doing so. In case of using multiple libs which use BCM, just manually close GPIO, SPI and other stuff you used.

#### Returns
true if cleaned up successfully, false if not.

#### `enum `[`Channel`](#classDAC8532_1a9247eea0fc5348cf9f1d70e826882253) {#classDAC8532_1a9247eea0fc5348cf9f1d70e826882253}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
A            | Channel A
B            | Channel B

Enumeration for channel used.

#### `enum `[`PowerDownMode`](#classDAC8532_1a9ac110d04f053af183a16a2b6a676f9f) {#classDAC8532_1a9ac110d04f053af183a16a2b6a676f9f}

 Values                         | Descriptions                                
--------------------------------|---------------------------------------------
None            | No power down mode - channel working normally
OutputTo1k            | Output connected to 1k resistance
OutputTo100k            | Output connected to 100k resistance
HighImpedance            | Output disconnected, high impedance mode

Enumeration for setting power mode.

# struct `DAC8532::Bits` {#structDAC8532_1_1Bits}

Structure containing bits for easy flag calculation.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `DAC8532::ChannelInfo` {#structDAC8532_1_1ChannelInfo}

Structure containing information (voltage and power down mode) for channel.

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`Channel`](#classDAC8532_1a9247eea0fc5348cf9f1d70e826882253)` `[`channel`](#structDAC8532_1_1ChannelInfo_1a09f870a536e509d10759614aa78d9591) | Used to identify which channel we are looking at
`public double `[`voltage`](#structDAC8532_1_1ChannelInfo_1a2c44086c37d4bd56aa04df7cfa1f2a1c) | Voltage set on channel at the moment
`public `[`PowerDownMode`](#classDAC8532_1a9ac110d04f053af183a16a2b6a676f9f)` `[`power_down_mode`](#structDAC8532_1_1ChannelInfo_1a35058e41120df85fc0e3a3e69a8336dc) | Power mode of channel

## Members

#### `public `[`Channel`](#classDAC8532_1a9247eea0fc5348cf9f1d70e826882253)` `[`channel`](#structDAC8532_1_1ChannelInfo_1a09f870a536e509d10759614aa78d9591) {#structDAC8532_1_1ChannelInfo_1a09f870a536e509d10759614aa78d9591}

Used to identify which channel we are looking at

#### `public double `[`voltage`](#structDAC8532_1_1ChannelInfo_1a2c44086c37d4bd56aa04df7cfa1f2a1c) {#structDAC8532_1_1ChannelInfo_1a2c44086c37d4bd56aa04df7cfa1f2a1c}

Voltage set on channel at the moment

#### `public `[`PowerDownMode`](#classDAC8532_1a9ac110d04f053af183a16a2b6a676f9f)` `[`power_down_mode`](#structDAC8532_1_1ChannelInfo_1a35058e41120df85fc0e3a3e69a8336dc) {#structDAC8532_1_1ChannelInfo_1a35058e41120df85fc0e3a3e69a8336dc}

Power mode of channel

Generated by [Moxygen](https://sourcey.com/moxygen)