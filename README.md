# Oodle Homebrew tap

Oodle is observability built for agents. This tap installs oodle-cli, the Oodle command line tool, for engineers and their coding agents. It works on macOS and Linux, on Intel and ARM.

## Install

```sh
brew install oodle-ai/oodle/oodle
```

Installing by this full name trusts only the Oodle formula. Homebrew 6.0.0 and later ask for that trust before they install from a tap that is not Homebrew's own.

To tap first and install by the short name, trust the formula first.

```sh
brew tap oodle-ai/oodle
brew trust --formula oodle-ai/oodle/oodle
brew install oodle
```

Check the install, and upgrade later.

```sh
oodle version
brew upgrade oodle
```

## Next steps

The [oodle-cli README](https://github.com/oodle-ai/oodle-cli) covers sign-in and every command. Oodle's docs are at https://docs.oodle.ai.

## About the formula

The oodle-cli release pipeline writes Formula/oodle.rb at each release. Don't edit it by hand.

## Report a problem

Open an issue at https://github.com/oodle-ai/oodle-cli/issues. To report a security problem, email security@oodle.ai.

## License

Apache-2.0
