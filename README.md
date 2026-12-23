# InterviewWhisperer for Mac

InterviewWhisperer listens to your interview call and shows an answer, built from your own resume, in a window over the call. Coding question on the screen? Press Command+W and it reads the screen.

This page holds the installers. The app is not open source, so you won't find the code here.

[![The InterviewWhisperer window with an answer and its code](https://interviewwhisperer.app/overlay-answer.png)](https://interviewwhisperer.app/demo?utm_source=github&utm_medium=readme)

## Get it

- **Mac** (Apple Silicon, macOS 13 or newer): [interviewwhisperer.app](https://interviewwhisperer.app/?utm_source=github&utm_medium=readme), or the `.dmg` from [Releases](https://github.com/QuietIntelligenceLLC/iw-downloads/releases/latest)
- **Windows 10 and 11** (beta): [iw-downloads-win](https://github.com/QuietIntelligenceLLC/iw-downloads-win)
- **First look with no install:** [the demo in your browser](https://interviewwhisperer.app/demo?utm_source=github&utm_medium=readme), 30 seconds

The first 10 minutes are free, with no card and no AI key.

## Check the file before you trust it

The Mac app is signed by Quiet Intelligence LLC and checked by Apple. You can see that yourself:

```
spctl -a -vv /Applications/InterviewWhisperer.app
```

It must say `accepted`, `source=Notarized Developer ID` and `origin=Developer ID Application: Quiet Intelligence LLC (XH2327BVX8)`.

There is also a [2 MB check app](https://github.com/QuietIntelligenceLLC/iw-downloads/releases/tag/check-v1) that shows, on your own Mac, if our window appears in a screen capture. Do that before the interview, not during it.

## More

- [Prices](https://interviewwhisperer.app/pricing?utm_source=github&utm_medium=readme)
- [What the interview platform can see](https://interviewwhisperer.app/detection?utm_source=github&utm_medium=readme): Zoom, Teams, Google Meet, HackerRank and others
- [18 interview assistants on GitHub, compared](https://interviewwhisperer.app/ai-interview-assistant-github?utm_source=github&utm_medium=readme), if you want one whose code you can read
- Help: support@interviewwhisperer.app
