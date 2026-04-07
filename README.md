# ESP LCD Touch AXS5106L Driver

A touch driver for the AXS5106L capacitive touch controller designed for use with ESP32 and Arduino platforms. This driver provides an interface to read touch coordinates from the AXS5106L touch IC via I2C.

## Features

- Supports up to 5 simultaneous touch points
- I2C communication interface
- Interrupt-driven touch detection
- Coordinate rotation support (0°, 90°, 180°, 270°)
- Reset and interrupt pin handling
- Compatible with Arduino/ESP32 Wire library

## Installation

Copy the `esp_lcd_touch_axs5106l.h` and `esp_lcd_touch_axs5106l.cpp` files into your project directory.

## Usage

### Initialization

```cpp
#include <Wire.h>
#include "esp_lcd_touch_axs5106l.h"

// Define your pins
#define TOUCH_I2C_SDA    21
#define TOUCH_I2C_SCL    22
#define TOUCH_RST_PIN    19
#define TOUCH_INT_PIN    20
#define TOUCH_WIDTH      320
#define TOUCH_HEIGHT     240
#define TOUCH_ROTATION   0  // 0, 1, 2, or 3

TwoWire touchI2C = TwoWire(0);

void setup() {
    Serial.begin(115200);
    
    // Initialize I2C for touch
    touchI2C.begin(TOUCH_I2C_SDA, TOUCH_I2C_SCL);
    
    // Initialize touch driver
    bsp_touch_init(&touchI2C, TOUCH_RST_PIN, TOUCH_INT_PIN, 
                   TOUCH_ROTATION, TOUCH_WIDTH, TOUCH_HEIGHT);
}
```

### Reading Touch Data

```cpp
void loop() {
    // Read touch data from the controller
    bsp_touch_read();
    
    // Get touch coordinates
    touch_data_t touch_data;
    if (bsp_touch_get_coordinates(&touch_data)) {
        // Process touch data
        for (uint8_t i = 0; i < touch_data.touch_num; i++) {
            Serial.printf("Touch %d: x=%d, y=%d\n", 
                         i, touch_data.coords[i].x, touch_data.coords[i].y);
        }
    }
    
    delay(10);
}
```

## API Reference

### `bsp_touch_init()`
```cpp
void bsp_touch_init(TwoWire *touch_i2c, int tp_rst, int tp_int, 
                    uint16_t rotation, uint16_t width, uint16_t height);
```
Initialize the touch driver.

Parameters:
- `touch_i2c`: Pointer to TwoWire instance
- `tp_rst`: Reset pin number
- `tp_int`: Interrupt pin number
- `rotation`: Display rotation (0-3)
- `width`: Display width in pixels
- `height`: Display height in pixels

### `bsp_touch_read()`
```cpp
void bsp_touch_read(void);
```
Read raw touch data from the controller. Call this periodically to update touch state.

### `bsp_touch_get_coordinates()`
```cpp
bool bsp_touch_get_coordinates(touch_data_t *touch_data);
```
Get processed touch coordinates with rotation applied.

Parameters:
- `touch_data`: Pointer to touch_data_t struct to fill

Returns:
- `true` if touch data is available
- `false` if no touch or invalid parameters

## Data Structures

### `touch_data_t`
```cpp
typedef struct{
    coords_t coords[MAX_TOUCH_MAX_POINTS];
    uint8_t touch_num;
} touch_data_t;
```

### `coords_t`
```cpp
typedef struct{
    uint16_t x;
    uint16_t y;
} coords_t;
```

## Wiring

| AXS5106L Pin | ESP32 Pin | Description |
|--------------|-----------|-------------|
| VCC          | 3.3V      | Power supply |
| GND          | GND       | Ground |
| SDA          | GPIO21    | I2C Data |
| SCL          | GPIO22    | I2C Clock |
| RST          | GPIO19    | Reset |
| INT          | GPIO20    | Interrupt |

## Dependencies

- Arduino core (for ESP32 or other supported boards)
- Wire library (I2C communication)

## Notes

- The driver uses an interrupt-driven approach for efficient touch detection
- Touch coordinates are automatically adjusted based on the rotation parameter
- Maximum of 5 simultaneous touch points supported
- Ensure proper pull-up resistors on I2C lines if needed

## License

This driver is provided as-is for educational and integration purposes.