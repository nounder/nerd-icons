# Nerd Icons

Index & command line program for [Nerd Fonts](https://www.nerdfonts.com/) icons.

![./data/fzf.png]

```
$ bin/nerd-icons --help
NAME
    nerd-icons - Search and select Nerd Font icons using fzf

SYNOPSIS
    nerd-icons [FILTER] [OPTIONS]
    nerd-icons --help

DESCRIPTION
    Search through Nerd Font icons with an optional filter pattern. Icons
    can be searched by their icon glyph or class name. In terminal mode, an
    interactive fzf interface is displayed for selection. When piped,
    results are printed directly to stdout.

OPTIONS
    FILTER
        Optional. Filter pattern to search icons by name or class.
        Supports regular expressions for matching. If not provided,
        all icons are displayed.

    --source FILE_OR_URL
        Specify a custom TSV file or URL to load icon data from.
        If not provided, uses the default remote TSV file:
        https://media.githubusercontent.com/media/nounder/nerd-icons/refs/heads/main/data/icons.tsv

    -h, --help
        Display this help message and exit.

EXAMPLES
    # Search for "file" icons interactively
    nerd-icons file

    # Search and pipe to grep
    nerd-icons fa | grep archive

    # Use a custom local TSV file
    nerd-icons search --source /path/to/icons.tsv

    # Use a custom remote TSV file
    nerd-icons icon --source https://example.com/icons.tsv

DEPENDENCIES
    Required:
        - curl (for downloading remote TSV files)

    Optional:
        - fzf (for interactive selection)
        - less (for paged output in terminal mode)
        - pbcopy/xclip/wl-copy (for clipboard support)
```
