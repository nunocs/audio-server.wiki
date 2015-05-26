19-05-2015

# Small Issues

- processor listener positions in config (2 bytes for processor base flags?)
- explicit size types (everywhere)
- core::waves filename = string
- core::set_period updates all buffer sizes

# Large Issues

- finish keyframe implementation and tests (playbackState != PLAYING)
- separate config cases and complex methods, into smaller methods
- implement playback states
- kf start in msecs (method for conversion)
- wave generator must manage wave variables: upon wave filename change: same wav -> maintain position; different wave -> position=0 (managed by playback states)
- script has a playbackCommand var, wave has a playbackState var
- waveConfigData has a playback command field. wave::config (and possibly other methods)
 will manage its playbackState according to the command received.
- keyframe derives from waveConfigData. This allows wave::config to manage keyframes and external config cmds.
- primitive phase must start at zero
- script::render -> kf existence commands playback state
- script::render -> loop the keyframes instead of the buffer samples
- change processor during runtime

# DONE:

- variable period size (done)

