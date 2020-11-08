### Install from other repo
Run following command before install/update

`export TINYPILOT_INSTALL_VARS="tinypilot_repo=https://github.com/kjpett2/tinypilot.git"`

### Norwegian keyboard layout
Run following command before install/update

`export TINYPILOT_INSTALL_VARS="tinypilot_keyboard_layout=norwegian"`

Tip! Use multiple TINYPILOT_INSTALL_VARS by separating them  with space

`export TINYPILOT_INSTALL_VARS="tinypilot_keyboard_layout=norwegian tinypilot_repo=https://github.com/kjpett2/tinypilot.git"`

### Install/Update

`curl \`
  `--silent \`
  `--show-error \`
  `https://raw.githubusercontent.com/mtlynch/tinypilot/master/quick-install | \`
    `bash - && \`
  `sudo reboot`