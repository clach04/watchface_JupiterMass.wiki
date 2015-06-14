To Do list:

  * add icon (mono and color) DONE but pish from CloudPebble removed config source code so this can't be checked off yet
  * Locale support, see http://forums.getpebble.com/discussion/comment/132613/#Comment_132613
  * Add shake/tap for show seconds
  * Config support is implemented for font color for time and date (based on https://github.com/clach04/pebAppConfig and http://developer.getpebble.com/tools/color-picker/#0000FF). Ideas:
      * disable vibrate on Bluetooth disconnect
      * inverted mode for mono (https://forums.getpebble.com/discussion/21340/sdk3-how-would-you-adapt-config-page-on-the-phone-according-to-pebble-type-b-w-vs-color, also see InvertLayer in https://github.com/ygalanter/EffectLayer)
      * config withOUT a webserver, see:
          * without jQuery
              * https://github.com/ewedel/pebble-sunclock/blob/master/config/config.html
              * zeptojs http://forums.getpebble.com/discussion/22557/ios-error-calling-pebble-openurl-is-not-supported-outside-of-a-showconfiguration-event
          * https://github.com/bertfreudenberg/PebbleONE
          * http://forums.getpebble.com/discussion/9495/sdk2-beta3-pebble-openurl-data-works-on-ios-but-not-on-android and https://github.com/tomgidden/pebble-beebwatch/blob/os2/src/js/pebble-js-app.src.js
          * https://code.google.com/p/pebble-autoconfig/
  * Improve Bluetooth support using an image of some kind; png or path/line drawing (connected/disconnected and if there is a way airplane mode status http://forums.getpebble.com/discussion/21262/airplane-mode-bt-indication)
  * Update battery to be an image (or line/path drawing)

App store link https://apps.getpebble.com/en_US/application/556a4727da4c418e7800006f
