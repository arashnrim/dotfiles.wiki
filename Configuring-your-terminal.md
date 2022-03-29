This wiki page hopes to simplify and explain the steps you need to get started with this dotfiles repository. Everything's still a work in progress, though, and there may be mistakes along the way. Should you notice a mistake, please feel free to bring it up as an issue!

## Preparing for configuration

1. Ensure that you have installed the required shells and programs — these include:
    - zsh
    - fish
    - [fnm](https://github.com/Schniz/fnm)
    - [pyenv](https://github.com/pyenv/pyenv)
    - [Powerlevel10k](https://github.com/romkatv/powerlevel10k)

2. Install [yadm](https://yadm.io). Refer to the [installation instructions](https://yadm.io/docs/install) on yadm's documentation to figure out how to install it on your specific OS.

3. Clone this repository using `yadm clone`.

    ```bash
    yadm clone https://github.com/arashnrim/dotfiles
    ```

## Setting up zsh

Even though zsh will be used as a secondary shell, it's a little bit easier to set up. We'll set up zsh now, but if you'd like to only set up fish, check out the [next section](#setting-up-fish).

0. Ensure that you have a [Nerd Font](https://www.nerdfonts.com/) installed in your system.

1. Follow the [installation instructions](https://github.com/romkatv/powerlevel10k#installation) to get Powerlevel10k up and running.
    - Follow the instructions offered by the configuration wizard.
    - As for styling, my preference is as follows:
        - (1) Lean.
        - (1) Unicode.
        - (1) 256 colors.
        - (1) No.
        - (2) Two lines.
        - (1) Disconnected.
        - (1) No frame.
        - (2) Sparse.
        - (1) Few icons.
        - (1) Concise.
        - (y) Yes.
        - (1) Verbose (recommended).

2. Follow the [installation instructions](https://github.com/pyenv/pyenv#installation) to get pyenv up and running.

3. Follow the [installation instructions](https://github.com/Schniz/fnm#installation) to get fnm up and running.

## Setting up fish

1. Follow the [installation instructions](https://github.com/pyenv/pyenv#installation) to get pyenv up and running.

2. Follow the [installation instructions](https://github.com/Schniz/fnm#installation) to get fnm up and running.