## General Improvements and Bug Fixes

This is the final report for Google Summer of Code written by Ketan Gupta.

### Summary

My aim for the summer was to add a bunch of features in Tiled. This included small features (like improving the custom command system, autocrop, etc.) to some major features (layer locking, automatically resized maps and improving the polygon/polyline editing tools).

Apart from this, I also planned to fix some bugs that were discovered during the GSoC period mainly because I was expecting some bugs to come up due to the release of Tiled 1.0 version. Although, most of my time was spent in adding features itself.

You can take a look into my proposal here: [Proposal](https://docs.google.com/document/d/1Xkqn64VydIIK0J9WuLwGcUqbC0xY7Fs-KpXgF8lMwz4/).

I also tried to maintain regular blogs which showed my progress for that particular period. You can read all the updates [here](http://ketangupta.in/blog/archive/).

### Code

#### Automap

Pull request: [#1574](https://github.com/bjorn/tiled/pull/1574)

This was a small feature requested in [#642](https://github.com/bjorn/tiled/issues/642). Triggering this action results in resizing of the map to the region of current Tile Layer.

#### Custom Command System

Pull requests: [#1580](https://github.com/bjorn/tiled/pull/1580), [#1593](https://github.com/bjorn/tiled/pull/1593), [#1648](https://github.com/bjorn/tiled/pull/1648), [#1699](https://github.com/bjorn/tiled/pull/1699)

![custom command system](http://ketangupta.in/blog/images/tiled-commands-new.png)

I even made significant changes in the custom command system during my pre-GSoC contributions. These couple of pull requests added support for working directory ([#941](https://github.com/bjorn/tiled/issues/941)), used the debug console to show output of commands ([#1552](https://github.com/bjorn/tiled/issues/1552)) and some minor additions. I also added `%executablepath` magic variable.