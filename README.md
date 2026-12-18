# DeepMind 12D MIDI Editor & SysEx Librarian

Edit a Behringer DeepMind 12 or 12D, play it from an on-screen keyboard, and back up or restore any combination of banks A–H. The editor runs locally in a browser. The hardware produces the sound.

**[Download the standalone editor](https://github.com/Kayman18/Deepmind12d-Sysex-loader/raw/refs/heads/main/DeepMind12-Editor.html)** · [View source](DeepMind12-Editor.html) · [Bank transfers](#sysex-librarian)

![Main panel showing the Amber Clouds example patch, filter and envelope controls, and 49-key piano](screenshots/main-panel.png)

## Connect the synth

1. Download [DeepMind12-Editor.html](DeepMind12-Editor.html) using GitHub’s **Download raw file** button. The file contains the HTML, CSS and JavaScript. There is no build step.
2. Connect the DeepMind by USB or use both directions of a MIDI interface. Connect speakers or headphones to the synth or monitor its audio through your interface.
3. Open the saved file in a desktop browser with Web MIDI and SysEx support, such as Chrome or Edge. Click **Connect MIDI** and allow SysEx access.
4. Select the DeepMind input and output. Match **Ch** and **Device ID** to the synth. Click **Sync from synth** to read the current edit buffer.

If your browser blocks MIDI access from a local file, run the following command in the folder containing the editor, then open [the local editor](http://localhost:8000/DeepMind12-Editor.html).

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## Play and edit

- **Panel** gives you the oscillators, filters, LFOs, arpeggiator and envelopes. Select **VCA**, **VCF** or **MOD** to assign the four envelope faders. **Curves** switches them to curve editing.
- Drag a fader, scroll over it or use the arrow keys. Hold **Shift** with an arrow key for steps of 10. Double-click a bipolar fader to center it.
- Play the 49-key piano with the pointer. Press lower on a key for more velocity. On a computer keyboard, use **A** through **;** for white keys, **W E T Y U O P** for black keys and **Z / X** for octave changes.
- Open **Panel settings** to rename the program or enable **Live follow**, which reads the edit buffer every 1.5 seconds. **All parameters** exposes additional controls. The send menu offers full-range NRPN or CC where available.

## SysEx librarian

![SysEx librarian with synth banks A and C selected and file banks B and D mapped to them](screenshots/sysex-librarian.png)

### Back up banks to a file

Select one or more synth banks, check the filename and click **Pull & Save**. Each bank contains 128 programs. **Select all** collects 1,024 programs into a single `.syx` file.

The editor counts each slot once, retries missing programs and starts the download only after all selected banks arrive. **Save again** downloads the last completed backup during the current session.

### Restore or move banks

**Load to Synth starts writing immediately and overwrites all 128 programs in each destination bank.** Back up those banks first.

1. Click **Choose file** and open a complete bank backup.
2. Select as many destination banks as the file contains. Check every **File → Synth** mapping. The example above writes file bank B to synth bank A and file bank D to synth bank C.
3. Click **Load to Synth** once and leave the tab open. **Stop** cancels the remaining messages. Programs already written stay changed.
4. **Sent** means the editor finished transmitting. To check the result, pull the destination banks back under a new filename and compare the programs.

### Compatibility and troubleshooting

- The bank loader accepts protocol 6 program messages of 288 or 289 bytes and protocol 7 messages of 291 bytes. A bank needs 128 unique slots. Mixed sizes, mixed device IDs and incomplete or duplicate slots are rejected.
- For individual patches, use **Advanced SysEx tools**. **To edit buffer** auditions a program. **Store** overwrites the selected slot. The advanced tools also handle patterns, chord memory, global settings and raw messages.
- If a transfer stalls, check the message under **Pull & Save** and inspect **MIDI monitor**. Verify the input, output, device ID and SysEx permission. For slow interfaces, increase **Gap between messages** under **Advanced SysEx tools** before sending.
- A program bank backup covers the selected programs. Global settings, user patterns and calibration data have separate requests.

Both screenshots show the running editor with simulated MIDI and example data. The demo patches are illustrative. Browser testing included a simulated multi-bank backup and replay of a 128-program protocol 7 bank. Direct hardware write verification is still pending.
