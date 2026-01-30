# ESPHome RGB Status LED Component

A powerful ESPHome external component that provides intelligent RGB LED status indication by combining native ESPHome state monitoring with connection tracking and OTA progress indication.

## 🚀 Features

- **Native ESPHome Integration**: Hooks into ESPHome's application state for automatic error/warning detection
- **ESPHome Compatible Timing**: Matches internal status_led blink patterns exactly (60% error duty, 17% warning duty)
- **Connection Status Tracking**: Monitors WiFi and Home Assistant API connection status
- **OTA Progress Indication**: Shows visual feedback during Over-The-Air updates
- **Boot Phase Detection**: Indicates device startup status
- **Priority Management**: Intelligent priority system balancing status indications with user control
- **Full Customization**: Configurable colors, timing, and behavior
- **Power Saving Mode**: Optional OK state disabling for battery-powered devices
- **Clean Interface**: Simple YAML configuration with comprehensive automation support

## 📋 Status States & Priority

The component follows a strict priority system (highest to lowest):

| Priority | State | Color | Effect | Description |
|----------|-------|-------|--------|-------------|
| 10 | **OTA Error** | 🔴 Red | Fast Blink | Critical OTA failure |
| 9 | **OTA Begin** | 🔵 Blue | Solid | OTA update started |
| 8 | **OTA Progress** | 🔵 Blue | Blink | OTA in progress |
| 7 | **Error** | 🔴 Red | Fast Blink | System errors (configuration, hardware) |
| 6 | **Warning** | 🟠 Orange | Slow Blink | System warnings (sensor failures, etc.) |
| 5 | **Boot** | 🔴 Red | Solid | Device booting (first 10s) |
| 4 | **API Connected** | 🟢 Green | Solid | Home Assistant API connected |
| 3 | **WiFi Connected** | ⚪ White | Solid | WiFi connected (no API) |
| 2 | **User Control** | 🎨 Custom | User-defined | Manual user control |
| 1 | **OK** | 🟢 Green | Solid | Everything normal |

## 📋 Available Components

### 1. RGB Status LED (Full Version)
**Component Name:** `rgb_status_led`

A powerful event-driven component with comprehensive status indication:
- **11 Status States**: Error, Warning, Boot, WiFi, API, OTA, etc.
- **Multiple Effects**: None (solid), Blink, Pulse
- **Event-Driven Configuration**: Declarative YAML setup
- **Full Customization**: Per-event colors, brightness, effects
- **Priority Management**: Intelligent status vs user control

**Use Case:** Advanced status visualization, production deployments

### 2. RGB Status LED Simple
**Component Name:** `rgb_status_led_simple`

A minimal component that works exactly like vanilla status_led:
- **2 Status States**: Error, Warning only (like vanilla)
- **Vanilla Compatibility**: Exact timing and behavior
- **Manual RGB Control**: Full control when no status active
- **Minimal Configuration**: Simple setup like vanilla status_led
- **Lightweight**: Minimal memory and CPU usage

**Use Case:** Basic status monitoring, learning, simple deployments

## 🚀 Installation

### Method 1: GitHub Installation (Recommended)

Add both components from a single repository:

```yaml
# Add the external components
external_components:
  - source: github://Bluscream/esphome-status-led-rgb@main
    components: [rgb_status_led, rgb_status_led_simple]

# Choose which component to use
light:
  # Option 1: Full version with all features
  - platform: rgb_status_led
    id: system_status_led
    name: "System Status LED"
    red: out_led_r
    green: out_led_g
    blue: out_led_b
    
    # Event-driven configuration
    error:
      enabled: true
      color:
        red: 100%
        green: 0%
        blue: 0%
      effect: "blink"
    # ... other events
    
  # Option 2: Simple version (vanilla-like)
  # - platform: rgb_status_led_simple
  #   id: system_status_led
  #   name: "System Status LED"
  #   red: out_led_r
  #   green: out_led_g
  #   blue: out_led_b
  #   
  #   error_color:
  #     red: 100%
  #     green: 0%
  #     blue: 0%
  #   warning_color:
  #     red: 100%
  #     green: 50%
  #     blue: 0%
```

### Method 2: Local Installation

```bash
# In your ESPHome configuration directory
mkdir -p components
cd components
git clone https://github.com/Bluscream/esphome-status-led-rgb.git
```

Then use local components:
```yaml
external_components:
  - source: components/esphome-status-led-rgb
```

## 📋 Component Comparison

| Feature | Full Version | Simple Version |
|---------|--------------|---------------|
| **Status States** | 11 (Error, Warning, Boot, WiFi, API, OTA, etc.) | 2 (Error, Warning only) |
| **Configuration** | Event-driven with many options | Minimal like vanilla status_led |
| **Effects** | None, Blink, Pulse | Blink only |
| **Learning Curve** | Moderate | None |
| **Memory Usage** | ~200 bytes RAM | ~100 bytes RAM |
| **Flash Usage** | ~8KB | ~4KB |
| **Use Case** | Advanced monitoring | Basic monitoring |
| **Complexity** | Advanced | Simple |

## 🎯 Quick Start Examples

### Full Version Example
```yaml
external_components:
  - source: github://Bluscream/esphome-status-led-rgb@main
    components: [rgb_status_led]

light:
  - platform: rgb_status_led
    id: system_status_led
    name: "Advanced Status LED"
    red: out_led_r
    green: out_led_g
    blue: out_led_b
    
    error:
      enabled: true
      color: {red: 100%, green: 0%, blue: 0%}
      effect: "blink"
    
    warning:
      enabled: true
      color: {red: 100%, green: 50%, blue: 0%}
      effect: "blink"
    
    api_disconnected:
      enabled: true
      color: {red: 100%, green: 100%, blue: 0%}
      effect: "pulse"
    
    ok:
      enabled: false  # Power saving
```

### Simple Version Example
```yaml
external_components:
  - source: github://Bluscream/esphome-status-led-rgb@main
    components: [rgb_status_led_simple]

light:
  - platform: rgb_status_led_simple
    id: system_status_led
    name: "Simple Status LED"
    red: out_led_r
    green: out_led_g
    blue: out_led_b
    
    error_color:
      red: 100%
      green: 0%
      blue: 0%
    warning_color:
      red: 100%
      green: 50%
      blue: 0%
    
    error_blink_speed: 250ms
    warning_blink_speed: 1500ms
    brightness: 80%
```

## 🔧 Event Automations

Both components require the same event automations for WiFi, API, and OTA:

```yaml
# WiFi connection events
wifi:
  on_connect: 
    then:
      - lambda: 'id(system_status_led).set_wifi_connected(true);'
  on_disconnect: 
    then:
      - lambda: 'id(system_status_led).set_wifi_connected(false);'

# Home Assistant API events
api:
  on_client_connected:
    then:
      - lambda: 'id(system_status_led).set_api_connected(true);'
  on_client_disconnected:
    then:
      - lambda: 'id(system_status_led).set_api_connected(false);'

# OTA events
ota:
  on_begin:
    then:
      - lambda: 'id(system_status_led).set_ota_begin();'
  on_progress:
    then:
      - lambda: 'id(system_status_led).set_ota_progress();'
  on_end:
    then:
      - lambda: 'id(system_status_led).set_ota_end();'
  on_error:
    then:
      - lambda: 'id(system_status_led).set_ota_error();'
```

## 📁 Repository Structure

```
esphome-status-led-rgb/
├── components/
│   ├── rgb_status_led/
│   │   ├── __init__.py                    # Full component configuration
│   │   ├── rgb_status_led.cpp             # Full component implementation
│   │   └── rgb_status_led.h               # Full component header
│   └── rgb_status_led_simple/
│       ├── __init__.py                    # Simple component configuration
│       ├── rgb_status_led_simple.cpp       # Simple component implementation
│       ├── rgb_status_led_simple.h         # Simple component header
│       ├── README.md                       # Simple component docs
│       └── example-simple.yaml            # Simple component example
├── README.md                           # This file
├── LICENSE                             # MIT License
├── example-event-driven.yaml          # Full component example
├── example-power-saving.yaml          # Power saving example
└── .git/
```

## 🎯 When to Use Which Component

### Use Full Version When:
- ✅ You need comprehensive status monitoring
- ✅ You want connection state tracking (WiFi, API)
- ✅ You need OTA progress indication
- ✅ You want multiple visual effects
- ✅ You need per-event customization
- ✅ Production deployments with detailed monitoring

### Use Simple Version When:
- ✅ You just need basic error/warning indication
- ✅ You want vanilla status_led behavior with RGB
- ✅ Manual color control is important
- ✅ You want minimal configuration
- ✅ You're learning ESPHome component development
- ✅ Memory/CPU resources are limited

## 🔧 Technical Details

### ESPHome Compatibility
Both components use the same internal flags and timing as ESPHome's internal `status_led`:
- **Error**: `STATUS_LED_ERROR` (bit 4, 0x10)
- **Warning**: `STATUS_LED_WARNING` (bit 3, 0x08)
- **Error timing**: 250ms period, 150ms on (60% duty cycle)
- **Warning timing**: 1500ms period, 250ms on (17% duty cycle)

### Priority System
- **ERROR** takes precedence over **WARNING**
- Status indications override user control
- User control resumes when status clears

## 📚 Additional Resources

- [ESPHome Documentation](https://esphome.io/)
- [Internal status_led Component](https://esphome.io/components/status_led)
- [ESPHome External Components](https://esphome.io/components/external_components/)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues and pull requests for either component.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
