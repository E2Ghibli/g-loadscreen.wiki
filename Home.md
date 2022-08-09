# G-Loadscreen Wiki

The config can be found in `g-loadscreen/js/config.js`

## Colors

Colors can be in any CSS valid format like `rgba(60,60,60,1)` or `rgb(60,60,60)` for [Example](http://web.simmons.edu/~grovesd/comm244/notes/week3/css-colors#keywords)

For example you want to change the ´logs´ color go in the line for `logs color` looks like this `logs: "rgba(255, 255, 255, 0.46)"` and change to example `logs: "#fcba03"` or `logs: "rgb(255, 255, 255)"`

         background: "linear-gradient(45deg, rgba(0,0,0,1) 0%, rgba(85,85,85,1) 100%)",


         servername:
         [
            "rgba(250,250,250,1)",  // main color
            "rgba(66,66,66,1)"      // change color
         ],

         cursor_dot: "rgba(255,255,255,1)",
         cursor_ring: "rgba(255,255,255,1)",


         logs: "rgba(255, 255, 255, 0.46)",


         music_text: "rgba(117,117,117,1)",
         music_icons: "rgba(255,255,255,1)",


         nav_icon: "rgba(255,255,255,1)",
         nav_background:
         [
            "rgba(9,9,12,1)",       // front
            "rgba(20,21,26,0.6)"    // back
         ],
         nav_underline: "rgba(117,117,117,1)",
         nav_text: 
         [
            "rgba(255,255,255,0.6)",   // normal
            "rgba(255,255,255,1)"      // highlight
         ],


         loadingbar_background:
         [
            "rgba(66,66,66,1)",     // Pre-Map
            "rgba(88,88,88,1)",     // Map
            "rgba(110,110,110,1)",  // Post-Map
            "rgba(132,132,132,1)"   // Session
         ],
         loadingbar_text:
         [
            "rgba(66,66,66,1)",     // Pre-Map
            "rgba(88,88,88,1)",     // Map
            "rgba(110,110,110,1)",  // Post-Map
            "rgba(132,132,132,1)"   // Session
         ],


         waves:
         [
            "rgba(66,66,66,0.7)",      // back
            "rgba(88,88,88,0.5)",
            "rgba(110,110,110,0.3)",
            "rgba(132,132,132,1)"      // front
         ],

## NAV List

You can enable or disable the nav list by seting `true` to `false`

You can only set `max 3` sites if you want to remove one just remove the object

      enable: true,

      list:
      {

         website:
         [
            "Website",
            "https://discord.gg/qN8K7RHN35"
         ],

         discord:
         [
            "Discord",
            "https://discord.gg/qN8K7RHN35"
         ],

         teamspeak:
         [
            "Teamspeak",
            "https://discord.gg/qN8K7RHN35"
         ],


## Server Name

You can enable or disable the server name by seting `true` to `false`

`Phrases` are the string the will be use after the change time `no limit`

`Chars` are use for the animation of changing the Server Name can be any chars

`Change Time` how long it will wait for the next change

`Change Phrases Time` its the time how long the change will last

      enable: true,

      phrases:
      [
        'Ghibli',
        'ジブリ'
      ],

      chars: 'ぁあぃいぅうぇえぉおかがきぎくぐけげこごさざしじすずせぜそぞただちぢっつづてでとどなにぬのはばぱひびぴふぶぷへべぺほぼぽまむめもゃやゅゆょよらりるろゎわゐゑをんゔゕゖゝゞァアィイゥウェエォオカガキギクグケゲコゴサザシジスズセゼソゾタダチヂッツヅテデトドナニヌネノハバパヒビピフブプヘベペホボポマミリルレロヮワヰヱヲンヴヵヶヷヺ',

      changeTime: 15,

      changePhrasesTime: 80,

## Logs

You can enable or disable the logs by seting `true` to `false`

      enable: true,

## Music

You can enable or disable the music by seting `true` to `false`

`Music List` add here any Youtube ID but not all will work only the have set embed true

`Volume` set the default volume

`Text Prefix` set the default music text prefix

      enable: true,

      music: // YT ID
      [
         "A5dtj0oY6ek", "X6zgPJqnKZs"
      ],

      Volume: 20,

      TextPrefix: "NP:"
