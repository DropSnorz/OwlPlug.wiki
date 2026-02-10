Project feature in OwlPlug allows to scan DAW project files to extract referenced plugins. Plugins references in project files are compared to plugins installed in configured directories. This way, users can quickly identify missing plugins in the local setup.

⚠ DAW Project analysis is a new feature. For now, only Ableton Live, Reaper and Studio One are supported but other file formats may be supported in the future. The decision to support a DAW depends on various factor: technical constraints and format documentation, maintenance costs, and DAW popularity across the community.

## Supported Projects format and DAWs

This section displays DAWs project files supported by OwlPlug.

| DAW | DAW Version | Formats | OwlPlug Version |
|-----|----|---|----|
| Ableton | Ableton Live 8+ | Ableton Live Set (`.als`) | OwlPlug 1.25+ |
| Reaper| Reaper 7+ | Reaper Project (`.rpp`) | OwlPlug 1.26+ |
| Studio One | Studio One 7+ | Studio One Project (`.song`) | OwlPlug 1.32+ |

## Support Roadmap

These DAWs are currently **not supported** by OwlPlug. Refer to the related issue for status. You can suggest a new DAW by opening an issue or discussion in the GitHub repository.

| DAW | Issue |
|-----|----|
| Pro Tools | https://github.com/DropSnorz/OwlPlug/issues/215 |
| Cubase | https://github.com/DropSnorz/OwlPlug/issues/218 |
| Logic Pro | https://github.com/DropSnorz/OwlPlug/issues/216 |
| FL Studio | https://github.com/DropSnorz/OwlPlug/issues/309 |
| Traktion | https://github.com/DropSnorz/OwlPlug/issues/412 |
| Bitwig | https://github.com/DropSnorz/OwlPlug/issues/333 |
| Renoise | https://github.com/DropSnorz/OwlPlug/issues/264 |

Check [full list](https://github.com/DropSnorz/OwlPlug/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22DAW%20Project%20Support%22).