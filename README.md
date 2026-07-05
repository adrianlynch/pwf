# pwf

Print resolved file paths, shortening your home directory to `~`.

```sh
pwf ./src/file.ts
```

```text
~/developer/project/src/file.ts
```

Run `pwf` with no arguments to choose a file interactively with `fzf`.

```sh
pwf
```

## Requirements

- Bash
- `realpath` or `python3`
- `fzf` for interactive picking
- `fd` or `fdfind` is optional; `find` is used as a fallback

## Homebrew

This repo is intended to be installed by a personal Homebrew tap.

Example formula:

```ruby
class Pwf < Formula
  desc "Print file paths with home shortened to ~"
  homepage "https://github.com/adrianlynch/pwf"
  url "https://github.com/adrianlynch/pwf/archive/refs/tags/v0.1.0.tar.gz"
  sha256 "PUT_SHA256_HERE"
  license "MIT"

  depends_on "fzf"

  def install
    bin.install "pwf"
  end

  test do
    (testpath/"file.txt").write("test")
    assert_match testpath.to_s, shell_output("#{bin}/pwf #{testpath}/file.txt")
  end
end
```

## License

MIT
