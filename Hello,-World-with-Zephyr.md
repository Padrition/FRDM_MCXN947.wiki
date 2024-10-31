### Section Index
* [Hello, World with Zephyr]()
  - [Building first program](https://github.com/Padrition/FRDM_MCXN947/wiki/Hello,-World-with-Zephyr#building-first-program)
  - [Flashing first program](https://github.com/Padrition/FRDM_MCXN947/wiki/Hello,-World-with-Zephyr#flashing-first-program)
  - [Tinkering the first program](https://github.com/Padrition/FRDM_MCXN947/wiki/Hello,-World-with-Zephyr#tinkering-the-first-program)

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
> A device node is a special file that allows a program to interact with the device. In UNIX-like systems device nodes are typically listed in `/dev/` directory.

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