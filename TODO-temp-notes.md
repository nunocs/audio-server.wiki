19-05-2015

# Tests

- Test core methods individually
- Test wave methods individually

# Observations

# Small Issues

- separate config cases and complex methods, into smaller methods
- update test implementation (compare with script implementation)
- if () {
} else {
}
- location with public coords
- Remove processor input file positions
- location could be coordinates.h, with position and orientation.

# Large Issues

- processor base config: process listener position and orientation
- primitive phase must start at zero.
- processor base has core instance so that it can update the period size (no arg in constructor)
- playbackState should have an END command for the script to end a loop 
# DONE:

- variable period size
- wave generator must manage wave variables: upon wave filename change: same wav -> maintain position; different wave -> position=0 (managed by wave::config)
- kf start in msecs (method for conversion)
- keyframe derives from waveConfigData. This allows wave::config to manage keyframes and external config cmds.
- fixed size integer types (everywhere)
- core::waves filename = string
- processor listener positions in config (2 bytes for processor base class flags)
- processor listener orientation in config (acousticave processor)
- change processor during runtime.
- core::addGenerator returns generator id
- core::addSource returns the source id, uses generator id to load the source generator
- core::addSource via generator id (not the last gen added)
- readFrame linear interpolation
- move playbackstate to wave generator
- core:setGEn and core:addSource return signed ints (error cases...)
- add delay field to script

## Keyframe implementation:

- script::render -> loop the keyframes instead of the buffer samples.
- implement playback states
- script has a playbackCommand var, wave has a playbackState var
- waveConfigData has a playback command field. wave::config (and possibly other methods)
 will manage its playbackState according to the command received.
- script::render -> kf existence commands playback state.

