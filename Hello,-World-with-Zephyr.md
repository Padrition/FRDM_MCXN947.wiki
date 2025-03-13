### Section Index
* [Hello, World with Zephyr]()
  - [Building first program](https://github.com/Padrition/FRDM_MCXN947/wiki/Hello,-World-with-Zephyr#building-first-program)
  - [Flashing first program](https://github.com/Padrition/FRDM_MCXN947/wiki/Hello,-World-with-Zephyr#flashing-first-program)
  - [Tinkering the first program](https://github.com/Padrition/FRDM_MCXN947/wiki/Hello,-World-with-Zephyr#tinkering-the-first-program)
  - [Adding device support :green_circle: ](https://github.com/Padrition/FRDM_MCXN947/wiki/Hello,-World-with-Zephyr#adding-device-support)
    - [How devicetree is configured in Zephyr](https://github.com/Padrition/FRDM_MCXN947/wiki/Hello,-World-with-Zephyr#how-devicetree-is-configured-in-zephyr)

# Building and flashing programs on FRDM-MCXN947
In this section we will install(flash) on our board two programs to see if we have working Zephyr development environment. (See the [set up section](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr) if you have not yet.)

## Building first program

First we need to navigate to the Zephyr directory we created in the [previous section](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr).

In it you will need to source Pythons `venv` virtual environment if it is not sourced already.
#### Linux & macOS
```
source .venv/bin/activate
```

#### Windows
```
.venv\Scripts\activate.bat
```

this will enable us to use `west` utility.

Navigate to `/zephyr` directory, there are all necessary utilities, configurations, drivers and Zephyr RTOS itself.

From here we will build our first application. Zephyr provides multiple sample programs that are included in `/samples` directory. You can choose one you like, but here I will first guide you using `blinky` program that is included in '/basic/blinky'.

Use `west` to build it for our board:
```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 samples/basic/blinky
```

`west` has a `build` tool that will build a program for our board. The `-p always` flag will do a clean (re)build and `-b` flag specifies the board we are building for. Last we specify the program we want to build.

After a successful building our binary will be saved in `/build` directory.


## Flashing first program

After we successfully build the `blinky` program we can flash it onto our board.

First we need to have the board connected to our PC. Connect USB-C to MCU-Link(J17) port and USB to your computer.

Run `flash` tool:
```
west flash
```
If every thing goes correctly the `blinky` program will be flashed onto your *FRDM-MCXN947* board and you will see bright red RGB light glowing with 1 second period.

> [!NOTE]
> Blinky is by default install on *FRDM-MCXN947* boards and you might not notice any change

> [!IMPORTANT]
> When I first tried to flash a program on my board I would get error saying that LinkServer is not installed
> or is not properly configured. If you getting the same error you can refer to [this](https://github.com/Padrition/FRDM_MCXN947/wiki/Setting-up-Zephyr#installing-nxp-linkserver) sub section.

By default `west flash` will use `LinkServer` to install binary onto the *FRDM-MCXN947* board. But if you choose, you can flash it with `J-Link`, [here](https://docs.zephyrproject.org/latest/boards/nxp/frdm_mcxn947/doc/index.html#using-j-link) is the subsection from Zephyr that describes how to do that.

## Tinkering the first program

Lets tinker a bit our first `blinky` program, rebuild and reflash it onto our board.

As I wrote above `blinky` is a sample program located in `/zephyr/sample/basic/blinky` directory. There we can find some config files and `/src` directory.

If we open up `main.c` file in `/src` directory, we can see the `blinky` source code.
```C
#include <stdio.h>
#include <zephyr/kernel.h>
#include <zephyr/drivers/gpio.h>
```

First it includes header files that will provide use with `Input/Output`, `Public API for Zephyr kernel` and `Public API for Zephyr GPIO drivers`.

```C
#define SLEEP_TIME_MS   1000
```

Then it defines a macro `SLEEP_TIME_MS` for a value of milliseconds that need to elapse before switching the state of RGB light.

```C
#define LED0_NODE DT_ALIAS(led0)
```

The it defines a macro `LED0_NODE` to Zephyr's macro [DT_ALIAS](https://docs.zephyrproject.org/apidoc/latest/group__devicetree-generic-id.html#gaa49e19bbc39dc0d6f16b78a5d02482c9).
The `DT_ALIAS` macro returns a device node identifier for the aliased device.

> [!NOTE] 
> A devicetree is a special file structure that describes devices, their peripherals and allows a program to interact with the device. In UNIX-like systems device nodes are typically listed in `/dev/` directory.

We can find and read all aliases for the board in boards directory. For the *FRDM-MCXN947* we can navigate to `/zephyr/boards/nxp/frdm_mcxn947` and there we find multiple `dtsi` files, we need the `frdm_mcxn947.dtsi` file.
In this file we can see `/aliases` section:
```
/ {
	aliases{
		led0 = &red_led;
		led1 = &green_led;
		led2 = &blue_led;
		sw0 = &user_button_2;
		sw1 = &user_button_3;
		sdhc0 = &usdhc0;
		mcuboot-button0 = &user_button_2;
	};
```
Here on the left we have our `aliases` and on the right `device nodes` they alias.

Coming back to the `blinky` program:
```C
static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(LED0_NODE, gpios);
```
This declares a structure variable `led` of [gpio_dt_spec](https://docs.zephyrproject.org/apidoc/latest/structgpio__dt__spec.html).
`GPIO_DT_SPEC_GET` is a Zephyr macro that takes a `device node alias` and `property` name. In our case it will return GPIO informaion for `LED0_NODE` it defined erlier.


and finally the `main` function:
```C
int main(void)
{
	int ret;
	bool led_state = true;

	if (!gpio_is_ready_dt(&led)) {
		return 0;
	}

	ret = gpio_pin_configure_dt(&led, GPIO_OUTPUT_ACTIVE);
	if (ret < 0) {
		return 0;
	}

	while (1) {
		ret = gpio_pin_toggle_dt(&led);
		if (ret < 0) {
			return 0;
		}

		led_state = !led_state;
		printf("LED state: %s\n", led_state ? "ON" : "OFF");
		k_msleep(SLEEP_TIME_MS);
	}
	return 0;
}
``` 

First it defines two variables `ret` and `led_state`.

The with use of [gpio_is_ready_dt](https://docs.zephyrproject.org/apidoc/latest/group__gpio__interface.html#gaaec9ad17c08a0d527d66445fe82d8327) it validates that led port is ready, if not the program finishes.

Then it uses [gpio_pin_configure_dt](https://docs.zephyrproject.org/apidoc/latest/group__gpio__interface.html#ga423db4f985098ddcaa504ec430e91913) that takes `specification` and `extra_flags` parameters and configures a pin.

The macro `GPIO_OUTPUT_ACTIVE` configures GPIO pin as output and initializes to a logic 1(On).

Then it checks if 'ret' has error code (less than 0). If not it proceeds to the loop.

In the loop the `led` value is toggled by [gpio_pin_toggle_dt](https://docs.zephyrproject.org/apidoc/latest/group__gpio__interface.html#ga423db4f985098ddcaa504ec430e91913) and saved to `ret`, then it checked again for errors.

An at last it prints out led state and sleeps.


Lets try modify the code a bit.

```C
#define SLEEP_TIME_MS   2000
```

We will make it sleep for 2 seconds.

```C
#define LED0_NODE DT_ALIAS(led1)
```

And try to get green color.

```C
while (1) {
		ret = gpio_pin_toggle_dt(&led);
		if (ret < 0) {
			return 0;
		}
		printf("Ret: %d\n", ret);
...
```
Also lets print out `ret` value.

Build the `blinky` program:
```
west build -p always -b frdm_mcxn947/mcxn947/cpu0 samples/basic/blinky
```

Optionally connect to the board with serial port.

Flash the program to the board.
```
west flash
```

Our modification to the program successfully flashes to the board and we can see a green light flashing with 2 seconds period.

Alson in the serial console we can see the following output:
```
*** Booting Zephyr OS build v3.7.0-5370-g95cc�*** Booting Zephyr OS build v3.7.0-5370-g95cc5f53b82c ***
Ret: 0
LED state: OFF
Ret: 0
LED state: ON
Ret: 0
LED state: OFF
Ret: 0
LED state: ON
Ret: 0
LED state: OFF
Ret: 0
LED state: ON
Ret: 0
LED state: OFF
Ret: 0
LED state: ON
Ret: 0
LED state: OFF
Ret: 0
LED state: ON
```

## Adding device support
Tho `devicetree` in zephyr for `FRDM-MCXN947` defines most of the necessary peripherals and nodes sometimes there are some things that need to be set up or changed.

As an example I will use `Zephyrs` sample called [blinky_pwm](https://github.com/zephyrproject-rtos/zephyr/tree/main/samples/basic/blinky_pwm), that uses pwm on a led to blink it with changing duty cycle and period.
In the moment of writing, building this sample:
```
west build  -p always -b frdm_mcxn947/mcxn947/cpu0 samples/basic/blinky_pwm/
```
results in an error:
```
error: '__device_dts_ord_DT_N_ALIAS_pwm_led0_P_pwms_IDX_0_PH_ORD' undeclared here (not in a function)
   92 | #define DEVICE_NAME_GET(dev_id) _CONCAT(__device_, dev_id)
      |                                         ^~~~~~~~~
```

which says that it cannot find a `pwm_led0` device. The naive thing to do would be to copy a definition of some `led` node from `frdm_mcxn947.dtsi` and configure it as a pwm :
```
#include "frdm_mcxn947-pinctrl.dtsi"
#include <zephyr/dt-bindings/i2c/i2c.h>
#include <zephyr/dt-bindings/input/input-event-codes.h>
#include <zephyr/dt-bindings/pwm/pwm.h>

/ {
	aliases{
		led0 = &red_led;
		led1 = &green_led;
		led2 = &blue_led;
		sw0 = &user_button_2;
		sw1 = &user_button_3;
		sdhc0 = &usdhc0;
		pwm_led_0 = &pwm_green_led;
	};

	leds {
		compatible = "gpio-leds";
		green_led: led_1 {
			gpios = <&gpio0 27 GPIO_ACTIVE_LOW>;
			label = "Green LED";
			status = "disabled";
		};
		blue_led: led_2 {
			gpios = <&gpio1 2 GPIO_ACTIVE_LOW>;
			label = "Blue LED";
			status = "disabled";
		};
		red_led: led_3 {
			gpios = <&gpio0 10 GPIO_ACTIVE_LOW>;
			label = "Red LED";
			status = "disabled";
		};
	};

	pwmleds {
		compatible = "pwm-leds";
		pwm_green_led: led_1_pwm {
			gpios = <&gpio0 27 255 PWM_POLARITY_NORMAL>;
			label = "Green pwm LED";
			status = "disabled";
		};
	};
...
```
this results in another error :
```
devicetree error: 'gpios' appears in /pwmleds/led_1_pwm in /home/padrition/Zephyr/zephyr/build/zephyr/zephyr.dts.pre, but is not declared in 'properties:' in /home/padrition/Zephyr/zephyr/dts/bindings/led/pwm-leds.yaml
```

Instead let's reference [MCX Nx4x Reference Manual](https://www.nxp.com/webapp/Download?colCode=MCXNX4XRM) (which supports MCXN54x and MCXN94x as well). In chapter 12 `Signal Multiplexing` (page 285) there is a table with pins and their functions. Here are pins that interest us the most now:
`P0_10`
```
Pinmux Assignment
ALT0 - PO_10
ALT2 - FC0_P6
ALT4 - CT0_MAT0
ALT6 - FLEXIO0_D2
```
`P0_27`
```
Pinmux Assignment
ALT0 - PO_10
ALT2 - FC1_P3
ALT4 - CT0_MAT3
```
`P1_02`
```
Pinmux Assignment
ALT0 - P1_2
ALT1 - TRIG_OUT0
ALT2 - FC3_P2
ALT3 - FC4_P6
ALT4 - CT1_MAT0
ALT5 - SCT0_IN6
ALT6 - FLEXIO0_D10
ALT9 - ENET0_MDC
ALT10 - SAI1_TXD0
ALT11 - CAN0_TXD
```

Here we have 3 common functions for led pins: `ALT0' is a `GPIO` function, `ALT2` is `FLEXCOMM` function and `ALT4` is `CTIMER` function.
Of all three the `CTIMER` is what we need to look further into. 

In chapter 48 `Standard Counter/Timers (CTIMER)` (page 1766) there is the following information:
```
This chip includes 5x standard 32-bit capture/match/pwm timers. Each timer has up to 4x capture and 4x match registers with
corresponding inputs and outputs.
```
From here we find that a `CTIMER` chip has a `pwm` mode. Hence for led pins we can configure their `ALT4` functions to `pwm` mode and use for example in `blinky pwm` sample.

### How devicetree is configured in Zephyr
To use `CTIMER` we first need to configure it. This is likely that the peripheral we need to use is already defined somewhere in the `devicetree` or in `devicetree include files`. 
For example in the `devicetree` of `FRDM-MCXN947` board that's located in `/Zephyr/zephyr/boards/nxp/frdm_mcxn947/frdm_mcxn947_mcxn947_cpu0.dts` we can find `ctimer0` peripheral:
```
/dts-v1/;

#include <nxp/nxp_mcxn94x.dtsi>
#include "frdm_mcxn947.dtsi"

/ {
	model = "NXP FRDM_N94 board";
	compatible = "nxp,mcxn947", "nxp,mcx";
...

&ctimer0 {
	status = "okay";
};
```

But it is not defined there. In the `frdm_mcxn947_mcxn947.dts` things are mostly getting set to enabled (`okay` status) and it also includes 2 `devicetree include` files.
The `frdm_mcxn947.dtsi` is an include file that configures some core functionality of `FRDM-MCXN947`, for example here are definitions of `green_led`,`blue_led` and `red_led` using `ALT0` or `GPIO` function.
```
leds {
		compatible = "gpio-leds";
		green_led: led_1 {
			gpios = <&gpio0 27 GPIO_ACTIVE_LOW>;
			label = "Green LED";
			status = "disabled";
		};
		blue_led: led_2 {
			gpios = <&gpio1 2 GPIO_ACTIVE_LOW>;
			label = "Blue LED";
			status = "disabled";
		};
		red_led: led_3 {
			gpios = <&gpio0 10 GPIO_ACTIVE_LOW>;
			label = "Red LED";
			status = "disabled";
		};
	};
```

But the `CTIMER` is not configured here. Later we might choose to configure it here or in an `overlay` file, I will provide example of how to do it using `overlay` file, but both approaches are quite similar.

Let's exam other include in `frdm_mcxn947_mcxn947_cpu0.dts` the `nxp_mcxn94x.dtsi`. Here we find some definitions for `sram`, `peripheral` and `flexspi` and also an include of `nxp_mcxn94x_common.dtsi`.

In the `nxp_mcxn94x_common.dtsi` we find the most definitions and configurations done for `FRDM-MCXN947`. In `&peripheral` we find definition of all 5 `CTIMER`s :
```
ctimer0: ctimer@c000 {
		compatible = "nxp,lpc-ctimer";
		reg = <0xc000 0x1000>;
		interrupts = <31 0>;
		status = "disabled";
		clk-source = <1>;
		clocks = <&syscon MCUX_CTIMER0_CLK>;
		mode = <0>;
		input = <0>;
		prescale = <0>;
	};

	ctimer1: ctimer@d000 {
		compatible = "nxp,lpc-ctimer";
		reg = <0xd000 0x1000>;
		interrupts = <32 0>;
		status = "disabled";
		clk-source = <1>;
		clocks = <&syscon MCUX_CTIMER1_CLK>;
		mode = <0>;
		input = <0>;
		prescale = <0>;
	};

	ctimer2: ctimer@e000 {
		compatible = "nxp,lpc-ctimer";
		reg = <0xe000 0x1000>;
		interrupts = <34 0>;
		status = "disabled";
		clk-source = <1>;
		clocks = <&syscon MCUX_CTIMER2_CLK>;
		mode = <0>;
		input = <0>;
		prescale = <0>;
	};

	ctimer3: ctimer@f000 {
		compatible = "nxp,lpc-ctimer";
		reg = <0xf000 0x1000>;
		interrupts = <55 0>;
		status = "disabled";
		clk-source = <1>;
		clocks = <&syscon MCUX_CTIMER3_CLK>;
		mode = <0>;
		input = <0>;
		prescale = <0>;
	};

	ctimer4: ctimer@10000 {
		compatible = "nxp,lpc-ctimer";
		reg = <0x10000 0x1000>;
		interrupts = <56 0>;
		status = "disabled";
		clk-source = <1>;
		clocks = <&syscon MCUX_CTIMER4_CLK>;
		mode = <0>;
		input = <0>;
		prescale = <0>;
	};
```

To learn more about `ctimers` we can search for `nxp,lpc-ctimer.yaml` file, it's name is also set as a value to `compatible` in `ctimer` configurations.

There we find:
```yaml
description: NXP MCUX Standard Timer/Counter

compatible: "nxp,lpc-ctimer"

include: base.yaml

properties:
  reg:
    required: true

  interrupts:
    required: true

  clk-source:
    type: int
    required: true
    description: clock to use

  mode:
    type: int
    required: true
    description: timer mode

  input:
    type: int
    required: true
    description: input channel

  prescale:
    type: int
    required: true
    description: prescale value
```
Also this files are used to generate `Zephyrs` web documentation and `nxp,lpc-ctimer` can be vied at [this page](https://docs.zephyrproject.org/3.7.0/build/dts/api/bindings/timer/nxp%2Clpc-ctimer.html)

Unfortunately in `nxp,lpc-ctimer.yaml` there are not many things that could help us to set `ctimer` to `pwm` mode. Instead we need `nxp,ctimer-pwm.yaml` file :
```yaml
description: NXP CTimer PWM

compatible: "nxp,ctimer-pwm"

include: [pwm-controller.yaml, pinctrl-device.yaml, base.yaml, "nxp,lpc-ctimer.yaml"]

properties:
  reg:
    required: true

  prescaler:
    type: int
    default: 1
    description: prescaling value

  clk-source:
    type: int
    required: true
    description: clock to use

  "#pwm-cells":
    const: 3

pwm-cells:
  - channel
  - period
  - flags
```
Here are properties that `ctimer` needs to have to be able to work in `pwm` mode and also includes from other properties.

With all that knowledge we can proceed to configure red led to `pwm` mode.

To do so I will use `overlay` file that I will create inside `blinky_pwm/board/` directory. The `ovarlay` needs to have the same name as the device, I our case it's `frdm_mcxn947_mcxn947_cpu0.overlay`. When building `Zephyr` looks for `overlay` file for the device it building to, so there is no need to register it somewhere.

Here is the `frdm_mcxn947_mcxn947_cpu0.overlay` file:
```
#include <zephyr/dt-bindings/pwm/pwm.h>
#include <nxp/mcx/MCXN947VDF-pinctrl.h>

/ {
    aliases {
        pwm-led0 = &red_pwm_led;
    };

    pwmleds {
        compatible = "pwm-leds";
        red_pwm_led: pwm_led_0 {
            pwms = <&ctimer0 0 10 PWM_POLARITY_NORMAL>;
            label = "User PWM LD0";
        };
    };
};

&ctimer0 {
    compatible = "nxp,ctimer-pwm";
    #pwm-cells = <3>;
    status = "okay";
    pinctrl-0 = <&pinmux_ctimer0_pwm>;
	pinctrl-names = "default";
};

&pinctrl {
    pinmux_ctimer0_pwm: pinmux_ctimer0_pwm {
        group0 {
            pinmux = <CT0_MAT0_PIO0_10>;
            slew-rate = "fast";
            drive-strength = "low";
        };
    };
};
```

Firs of all it includes macros for `pwm` configuration (`PWM_POLARITY_NORMAL`) and pin macros for `FRDM-MCXN947` (`CT0_MAT0_PIO0_10` which corresponds to `CTIMER` function of `P0_10` pin).

```
&pinctrl {
    pinmux_ctimer0_pwm: pinmux_ctimer0_pwm {
        group0 {
            pinmux = <CT0_MAT0_PIO0_10>;
            slew-rate = "fast";
            drive-strength = "low";
        };
    };
};
```
This piece of configuration defines a node `pinmux_ctimer0_pwm` that assign itself to pinmux pin function pair `CT0_MAT0_PIO0_10`. And then it gets used in `&ctimer0`:
```
&ctimer0 {
    compatible = "nxp,ctimer-pwm";
    #pwm-cells = <3>;
    status = "okay";
    pinctrl-0 = <&pinmux_ctimer0_pwm>;
    pinctrl-names = "default";
};
```
Here we set `ctimer0` compatible to `nxp,ctimer-pwm`, if we do not do so and leave it on `nxp,lpc-ctimer.yaml` `Zephyr` would give us an error that properties used in `ctimer0` ('#pwm-cells', `pinctrl-0`, 'pinctrl-names') are not defined in `nxp,lpc-ctimer.yaml`. Then we set `ctimer0` to status `okay` and give it control over it's `P0_10` pin. 

Then we finally can set its polarity and give it some more friendly alias:
```
/ {
    aliases {
        pwm-led0 = &red_pwm_led;
    };

    pwmleds {
        compatible = "pwm-leds";
        red_pwm_led: pwm_led_0 {
            pwms = <&ctimer0 0 10 PWM_POLARITY_NORMAL>;
            label = "User PWM LD0";
        };
    };
};
```

After building and flashing `blinky_pwm` with the `overlay` file. The red led blinks with changing period and duty cycle.