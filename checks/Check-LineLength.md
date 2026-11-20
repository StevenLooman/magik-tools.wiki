<!-- markdownlint-disable MD013 MD024 -->
# `line-length` - Having to scroll horizontally makes it harder to get a quick overview and understanding of any piece of code

By default, a line is reported when it is longer than 120 characters.

## Non-compliant Code Example

    _local message << write_string("Parcel ", parcel.id, " of owner ", parcel.owner, " has an area of ", parcel.area, " square metres")
    

## Compliant Code Example

    _local message << write_string("Parcel ", parcel.id, " of owner ", parcel.owner,
                                   " has an area of ", parcel.area, " square metres")
    

## Options

| Option | Default value | Description |
| --- | --- | --- |
| line-length.max-line-length | 120 | Maximum number of characters on a single line |
| line-length.tab-width | 8 | The width of a tab character |

> [!NOTE]
> This page is generated. Any changes made to this page through the wiki will be lost in the future.
