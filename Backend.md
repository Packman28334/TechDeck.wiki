# Backend
- Python3
- Built around FastAPI
- Separated into subsystems for different things under its control
- Show files
    - Contains cue lists, audio and image libraries, and various show-wide subsystem configuration (e.g. playback number(s) for MagicQ)
    - Basically renamed ZIP files
        - This isn’t stupid. Basically everything does this. Including Microsoft Office files.
        - Trust me bro(Trust will be Trusted - Capt Tech)
- Each cue contains a description of when to call the cue, a cue trigger (manual vs timed), and a list of subsystem commands to call
- Commands are executed sequentially, with the next command starting once the previous command has fully finished executing
- Cues do not contain indices, they are simply based around their order in the JSON file
- There are “blackout” cues which you can add to the cue list to signify when blackouts are wanted without having to create a dedicated cue (basically a macro)
- All connections to subsystems are done through the backend, all cues and show files are processed solely on the backend, the frontend should be only responsible for programming and handling the manual cue trigger
## Subsystems
### Sound Mixing (Yamaha TF3)
- Uses Yamaha’s proprietary RPC
- https://github.com/BrenekH/yamaha-rcp-docs
- **Cue commands**:
    - Enable channel(s)
    - Disable channel(s)
    - Set fader level on channel(s)
    - Recall scene (?) (would be very slow and not suited for mid-show use)
    - Mute all mics
    - Restore muted mics
	
### Lighting (MagicQ)
- Uses Open Sound Control (via [python-osc](https://pypi.org/project/python-osc/))
- https://secure.chamsys.co.uk/docs/magicq/open-sound-control/OSC.html
- Just advances through the existing cues stored in a playback (as selected by the show configuration)
- **Cue commands**:
    - Next cue on playback
    - Jump to cue on playback
    - Select brightness on playback
    - Flash playback
    - Call macro defined in the EXECUTE window (?)
    - Change playback (doesn’t send an OSC request to the board other than turning off the previous playback, and turning on the new one)
    - Enter blackout (leave safety strip enabled)
    - Exit blackout

### Spotlight
- Arbitrary text to display on a second window (on a second monitor)
- That’s about it
- Will probably need to run on another laptop on the network, connected to the backend on the master laptop
- **Cue commands**:
    - Change text shown on spotlight display

### Audio Cues
- A Tech Deck show will have an audio library (a folder of audio files)
- MP3 tags will not matter, the filenames will be used instead
- Benefit of not needing an external program to edit tags
- **Cue commands**:
    - Play sound (file, starting point, ending point, fade-out) - NON-BLOCKING
    - Stop playing sound (either fade-out or immediate)

### Background Images
- Similar to the audio library, a Tech Deck show will have a background library (folder of PNGs)
- Will display on another window on another monitor
- **Cue commands**:
    - Select backdrop
    - Enter blackout
    - Exit blackout