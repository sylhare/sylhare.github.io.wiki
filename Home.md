Welcome to the sylhare.github.io wiki!

## Git
### Git hub command line

https://robots.thoughtbot.com/git-interactive-rebase-squash-amend-rewriting-history
https://davidwalsh.name/squash-commits-git

http://stackoverflow.com/questions/651038/how-do-you-clone-a-git-repository-into-a-specific-folder
https://help.github.com/articles/importing-a-git-repository-using-the-command-line/
http://stackoverflow.com/questions/12254076/how-do-i-edit-my-global-git-config
http://stackoverflow.com/questions/2114111/where-does-git-config-global-get-written-to

## StackOverFlow
Do that to create button:

`<kdb> ctrl </kdb>`

Create a code snipper (`lang` can be also javascript or else):

```
<!-- begin snippet: js hide: false console: true babel: false -->
<!-- language: lang-html -->

//Enter code here

<!-- end snippet -->
```

## Github MarkDown

Mutliple line on table
with `<br>`:

| Format   | Tag example |
| -------- | ----------- |
| Headings | =heading1=<br>==heading2==<br>===heading3=== |
| New paragraph | A blank line starts a new paragraph |
| Source code block |  // all on one line<br> {{{ if (foo) bar else   baz }}} |

with `<ul>` and `<li>`:
| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
| <ul><li>item1</li><li>item2</li></ul>| See the list | from the first column|

with pure html:
<table>
  <tbody>
    <tr>
      <th>Tables</th>
      <th align="center">Are</th>
      <th align="right">Cool</th>
    </tr>
    <tr>
      <td>col 3 is</td>
      <td align="center">right-aligned</td>
      <td align="right">$1600</td>
    </tr>
    <tr>
      <td>col 2 is</td>
      <td align="center">centered</td>
      <td align="right">$12</td>
    </tr>
    <tr>
      <td>zebra stripes</td>
      <td align="center">are neat</td>
      <td align="right">$1</td>
    </tr>
    <tr>
      <td>
        <ul>
          <li>item1</li>
          <li>item2</li>
        </ul>
      </td>
      <td align="center">See the list</td>
      <td align="right">from the first column</td>
    </tr>
  </tbody>
</table>

with [Pandoc](https://stackoverflow.com/questions/19950648/how-to-write-lists-inside-a-markdown-table):

    +---------------+---------------+--------------------+
    | Fruit         | Price         | Advantages         |
    +===============+===============+====================+
    | Bananas       | $1.34         | - built-in wrapper |
    |               |               | - bright color     |
    +---------------+---------------+--------------------+
    | Oranges       | $2.10         | - cures scurvy     |
    |               |               | - tasty            |
    +---------------+---------------+--------------------+

with [multiline table](https://stackoverflow.com/questions/19950648/how-to-write-lists-inside-a-markdown-table):

    -------------------------------------------------------------
     Centered   Default           Right Left
      Header    Aligned         Aligned Aligned
    ----------- ------- --------------- -------------------------
       First    row                12.0 Example of a row that
                                        spans multiple lines.

      Second    row                 5.0 Here's another one. Note
                                        the blank line between
                                        rows.
    -------------------------------------------------------------


