## Krypton Configuration
`captcha:`
* `mode` - The captcha mode, either MAP or MENU
* `every_join` - Whether players should be prompted by a captcha every time they join the game. If false, only new players will have a captcha.
* `enable_fail_kick` - Whether players who fail the captcha a certain amount of times should be kicked from the game
* `fail_kick_max_attempts` - The maximum number of failed attempts until a player gets kicked. Only applies if enable_fail_kick is true
* `enable_on_startup` - Whether captchas should be enabled or disabled when the server starts
* `map:`
  * `code_length` - How many characters long the captcha map code should be
  * `use_numbers` - Whether numbers (0-9) should be in the code
  * `use_capital_letters` - Whether capital letters (A-Z) should be in the code
  * `block_look` - Whether players should be prevented from looking around while in a captcha
  * `use_protocol_lib` - Whether ProtocolLib should be used to detect players typing the code. This is useful for bypassing some punishment plugins where players are muted.
  * `allow_move:`
    * `enabled` - If true, players will be allowed to move for a certain amount of ticks after joining. This is to prevent client-side glitching where the player is stuck in the air.
    * `duration_ticks` - The number of ticks the player is allowed to move for.
  * `force_pitch:`
    * `enabled` - If true, the player will be forced to look at a certain pitch. This is useful if players cannot see the map.
    * `pitch` - The pitch to force to.
* `menu:`
  * `reopen_delay` - How often the captcha menu should reopen after the player closes if by pressing escape in ticks. This should be long enough to allow the player to disconnect.
