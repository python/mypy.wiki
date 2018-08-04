# Command line flag conventions

This section documents our style guide for formatting the output of running `mypy --help`.

## Flags

1.  The flag help text should start with a capital letter but never end with a period.

2.  Keep the flag help text brief -- ideally just a single sentence.

3.  All flags must be a part of a group, unless the flag is deprecated or suppressed.

4.  Avoid adding new flags to the "miscellaneous" groups -- instead add them to an
    existing group or, if applicable, create a new group. Feel free to move existing
    flags to a new group: just be sure to also update the documentation to match.

## Groups

1.  The group title and description should start with a capital letter.

2.  The first sentence of a group description should be written in the imperative mood.
    Tip: try substituting the group title and description into the following sentence:

    > {group_title}: these flags will {group_description}

    Feel free to add subsequent sentences that add additional details.

3.  If you cannot think of a meaningful description for a new group, omit it entirely.
    (E.g. see the "miscellaneous" sections).

4.  The group description should end with a period (unless the last line is a link). If you
    do end the group description with a link, omit the 'http://' prefix. (Some links are too
    long and will break up into multiple lines if we include that prefix, so for consistency
    we omit the prefix on all links.)

# Mypy documentation

## Formatting

Our documentation is rendered using the Read the Docs sphinx theme. See the following link for
a list of different formatting options:

https://sphinx-rtd-theme.readthedocs.io/en/latest/

It can also be helpful to consult the source code of the above guide when you're trying to figure
out how to format certain things:

https://github.com/rtfd/sphinx_rtd_theme/tree/master/docs/demo
