Project feature in OwlPlug allows to scan DAW project files to extract referenced plugins. Plugins references in project files are compared to plugins installed in configured directories. This way, users can quickly identify missing plugins in the local setup.

⚠ DAW Project analysis is a new feature. For now, only Ableton Live and Reaper are supported but other file formats will be supported in the future. The decision to support a DAW depends on various factor: technical constraints and format documentation, maintenance cost regarding updates, and DAW popularity across the community.

## Supported Projects format and DAWs

This section displays DAWs project files supported by OwlPlug.

| DAW | DAW Version | Formats | OwlPlug Version |
|-----|----|---|----|
| Ableton | Ableton Live 8+ | Ableton Live Set (`.als`) | OwlPlug 1.25+ |
| Reaper| Reaper 7+ | Reaper Project (`.rpp`) | OwlPlug 1.26+ |

## Support Roadmap

These DAWs are currently **not supported** by OwlPlug. Refer to the related issue for status. You can suggest a new DAW to be added by opening an issue or dicussion in the Github repository.

| DAW | Issue |
|-----|----|
| Pro Tools | https://github.com/DropSnorz/OwlPlug/issues/215 |
| Cubase | https://github.com/DropSnorz/OwlPlug/issues/218 |
| Logic Pro | https://github.com/DropSnorz/OwlPlug/issues/216 |
| Studio One | https://github.com/DropSnorz/OwlPlug/issues/217 |
| FL Studio | https://github.com/DropSnorz/OwlPlug/issues/309 |