## LocalAuthority — networking extension for Unity
Most multiplayer games involve each user controlling a single character.
Unity's built-in networking, UNET, works well for this.
UNET breaks down when players control no character, such as in an interactive sandbox environment.
In this case, networked methods for each independent object must be coupled to a monolithic "player" script.