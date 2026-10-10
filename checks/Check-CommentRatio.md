<!-- markdownlint-disable MD013 MD024 -->
# `comment-ratio` - The source code should have enough comments to explain the logic

The comment density is computed as: `comment_lines / (lines_of_code + comment_lines)`.

This matches the comment density as reported by SonarQube: a line with both code and a comment counts as a line of code and as a comment line, and the header comment of the file is not counted.

## Non-compliant Code Example

    _method a.b()
        ## Sum up the values.
        _local x << 1
        _local y << 2
        _local z << 3
        _local w << 4
        _return x + y + z + w
    _endmethod
    

## Compliant Code Example

    _method a.b()
        ## Sum up the values
        ## and return the result.
        _local x << 1  # first value
        _local y << 2  # second value
        _local z << 3  # third value
        _local w << 4  # fourth value
        _return x + y + z + w
    _endmethod
    

## Options

| Option | Default value | Description |
| --- | --- | --- |
| comment-ratio.min-comment-percentage | 25 | Minimum comment percentage |

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
