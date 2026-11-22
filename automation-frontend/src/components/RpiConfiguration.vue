<!-- Copyright (c) 2026 Kirk Rader -->

<template>
    <details :name="name">

        <summary>Raspberry Pi Configuration</summary>

        <div>

            <ol>
                <li>
                    <span class="copyable" @click="copy">sudo nano /etc/cloud/templates/hosts.debian.tmpl</span>
                </li>
                <li>
                    <pre class="copyable" @click="copy">192.168.68.54 c42996fffec424ab
192.168.68.73 pi5a
192.168.68.71 pi500plus</pre>
                </li>
            </ol>

            <hr />

            <pre class="copyable" @click="copy">[Desktop Entry]
Version=1.5
Name=automation
Name[en_US]=automation
Comment=Home automation frontend
Icon=/usr/local/share/automation.ico
Exec=open http://192.168.68.73:8080
Type=Application
Terminal=false</pre>

            <hr />

            <pre class="copyable" @click="copy">rpi-keyboard-fw-update</pre>

            <hr />

            <a href="https://github.com/raspberrypi/rpi-keyboard-config" target="_blank">
                https://github.com/raspberrypi/rpi-keyboard-config
            </a>

            <dl>
                <dt>
                    <pre class="copyable" @click="copy">rpi-keyboard-config -h</pre>
                </dt>
                <dd>
                    <pre>usage: rpi-keyboard-config [-h]
                           {info,unlock,lock,reset-keymap,reset-presets,get-version,help,leds,led,hue,brightness,effect,list-effects,preset,game,random-leds,list-keycodes,key} ...

Raspberry Pi Keyboard Config CLI

positional arguments:
  {info,unlock,lock,reset-keymap,reset-presets,get-version,help,leds,led,hue,brightness,effect,list-effects,preset,game,random-leds,list-keycodes,key}
                        Available commands
    info                Show keyboard information
    unlock              Unlock the keyboard
    lock                Lock the keyboard
    reset-keymap        Reset the keymap
    reset-presets       Reset the presets and direct LEDs
    get-version         Get the version of the keyboard
    help                Show help message (same as -h)
    leds                Commands for all LEDs
    led                 Commands for individual LEDs
    hue                 Get or set the hue of the keyboard
    brightness          Get or set the brightness of the keyboard
    effect              Get current effect or set RGB effects
    list-effects        List all supported RGB effects
    preset              Commands for RGB presets
    game                Run a game
    random-leds         Randomly test LEDs
    list-keycodes       List all available QMK keycodes
    key                 Commands for key keycodes

options:
  -h, --help            show this help message and exit</pre>
                </dd>
                <dt>
                    <pre class="copyable" @click="copy">rpi-keyboard-config list-effects</pre>
                </dt>
                <dd>
                    <pre>Supported RGB Effects:
ID  0: OFF
ID  1: Direct
ID  2: Solid Color
ID  3: Alphas Mods
ID  4: Gradient Up Down
ID  5: Gradient Left Right
ID  6: Breathing
ID  7: Band Sat
ID  8: Band Val
ID  9: Band Pinwheel Sat
ID 10: Band Pinwheel Val
ID 11: Band Spiral Sat
ID 12: Band Spiral Val
ID 13: Cycle All
ID 14: Cycle Left Right
ID 15: Cycle Up Down
ID 16: Rainbow Moving Chevron
ID 17: Cycle Out In
ID 18: Cycle Out In Dual
ID 19: Cycle Pinwheel
ID 20: Cycle Spiral
ID 21: Dual Beacon
ID 22: Rainbow Beacon
ID 23: Rainbow Pinwheels
ID 24: Raindrops
ID 25: Jellybean Raindrops
ID 26: Hue Breathing
ID 27: Hue Pendulum
ID 28: Hue Wave
ID 29: Typing Heatmap
ID 30: Digital Rain
ID 31: Solid Reactive Simple
ID 32: Solid Reactive
ID 33: Solid Reactive Wide
ID 34: Solid Reactive Multiwide
ID 35: Solid Reactive Cross
ID 36: Solid Reactive Multicross
ID 37: Solid Reactive Nexus
ID 38: Solid Reactive Multinexus
ID 39: Splash
ID 40: Multisplash
ID 41: Solid Splash
ID 42: Solid Multisplash
ID 43: Pixel Rain
ID 44: Pixel Fractal
ID 65535: (no name)

Total effects supported: 46

You can use either the ID number or any of the names listed above.</pre>
                </dd>
                <dt>
                    <pre class="copyable" @click="copy">rpi-keyboard-config info --ascii</pre>
                </dt>
                <dd>
                    <pre>Keyboard Model: PI500PLUS
Keyboard Variant: ANSI
Uptime: 69506 seconds
Raspberry Pi Keyboard Firmware Version: 1.2.0
Keyboard unlock keys:
    Row: 0, Col: 0 -> Keycode on layer 0: KC_ESCAPE
    Row: 3, Col: 13 -> Keycode on layer 0: KC_ENTER
Keyboard is locked.

┌────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┐
│0,0 │0,1 │0,2 │0,3 │0,4 │0,5 │0,6 │0,7 │0,8 │0,9 │0,10│0,11│0,12│0,13│0,14│PWR │
|ESCA| F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 |F10 |F11 |F12 |PRIN|DELE|    |
├────┼────┼────┼────┼────┼────┼────┼────┼────┼────┼────┼────┼────┼────┴────┼────┤
│1,0 │1,1 │1,2 │1,3 │1,4 │1,5 │1,6 │1,7 │1,8 │1,9 │1,10│1,11│1,12│1,14     │1,15│
|GRAV| 1  | 2  | 3  | 4  | 5  | 6  | 7  | 8  | 9  | 0  |MINU|EQUA|BACKSPACE|PAGE|
├────┴─┬──┴─┬──┴─┬──┴─┬──┴─┬──┴─┬──┴─┬──┴─┬──┴─┬──┴─┬──┴─┬──┴─┬──┴─┬───────┼────┤
│2,0   │2,2 │2,3 │2,4 │2,5 │2,6 │2,7 │2,8 │2,9 │2,10│2,11│2,12│2,13│2,14   │2,15│
| TAB  | Q  | W  | E  | R  | T  | Y  | U  | I  | O  | P  |BRAC|BRAC|BACKSLA|PAGE|
├──────┴┬───┴┬───┴┬───┴┬───┴┬───┴┬───┴┬───┴┬───┴┬───┴┬───┴┬───┴┬───┴───────┼────┤
│3,0    │3,2 │3,3 │3,4 │3,5 │3,6 │3,7 │3,8 │3,9 │3,10│3,11│3,12│3,13       │3,15│
|CAPS_LO| A  | S  | D  | F  | G  | H  | J  | K  | L  |SEMI|QUOT|   ENTER   |HOME|
├───────┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──┬─┴──────┬────┼────┤
│4,0       │4,2 │4,3 │4,4 │4,5 │4,6 │4,7 │4,8 │4,9 │4,10│4,11│4,13    │4,14│4,15│
|  SHIFT   | Z  | X  | C  | V  | B  | N  | M  |COMM|DOT |SLAS| SHIFT  | UP |END |
├─────┬────┴┬───┴─┬──┴────┴────┴────┴────┴────┴───┬┴───┬┴───┬┴───┬────┼────┼────┤
│5,0  │5,1  │5,2  │5,6                            │5,10│5,11│5,12│5,13│5,14│5,15│
|CTRL | GUI | ALT |             SPACE             |ALT |MO(1|CTRL|LEFT|DOWN|RIGH|
└─────┴─────┴─────┴───────────────────────────────┴────┴────┴────┴────┴────┴────┘</pre>
                </dd>
            </dl>
        </div>
    </details>
</template>

<style scoped>
.copyable {
    cursor: pointer;
}
</style>

<script setup>
import { mdiCopyright } from '@mdi/js';

const { name } = defineProps({

    name: {
        type: String,
        required: true,
    },
})

async function copy(event) {

    try {

        console.log(event.target.innerText)

        if (navigator.clipboard) {

            await navigator.clipboard.writeText(event.target.innerText)
        }

    } catch (error) {

        console.error(error)
    }
}
</script>