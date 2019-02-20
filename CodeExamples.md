<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Sample VDF](#sample-vdf)
- [Code Examples](#code-examples)
  - [Awk to read configuration to variable](#awk-to-read-configuration-to-variable)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Sample VDF
```
"UserLocalConfigStore"
{
        "Software"
        {
                "Valve"
                {
                        "Steam"
                        {
                                "SteamDefaultDialog"            "#app_games"
                                "SSAVersion"            "3"

                                "Apps"
                                {
                                        "2570"
                                        {
                                                "Hidden"                "1"
                                                "tags"
                                                {
                                                        "330"           "ALL"
....
```

# Code Examples
## Awk to read configuration to variable
```
    apps_section=$(awk '/^\t\t\t\t\t}$/{next}
      /^\t\t\t\t\t\t}$/{next}
      /^\t\t\t\t"Apps"$/{f=1;next}
      f&&/^\t\t\t\t\t"[0-9]+"$/{n=1;print;next}
      n&&/^\t\t\t\t}$/{n=0;f=0} ; n' "$1"
```
Breaking this down line by line, we are assigning the output of awk to the `$apps_section` variable.

The first two lines are skipping sections that will only contain a closing bracket. We use `{next}` to skip after matching our [regex](https://regexr.com/). `^$` are the start and end of the line, with the correct number of tabs using `\t` preceding the bracket `}`.

the third line, `/^\t\t\t\t"Apps"$/{f=1;next}`, does another regex search for the line containing `"Apps"` and then sets the variable `f` to `1` with `f=1`. It doesn't print anything and goes to the next [record](https://www.gnu.org/software/gawk/manual/html_node/Records.html). The reason we do this is because we want nothing from the file until this variable is set. We also don't want the `"Apps"` line or its bracket, since we are printing individual games.

The fourth line, `f&&/^\t\t\t\t\t"[0-9]+"$/{n=1;print;next}`, requires `f` to already be set and checks for another [pattern](https://www.gnu.org/software/gawk/manual/html_node/Pattern-Overview.html#Pattern-Overview) containing `"[0-9]+"` which is regex that matches any number of digits (requires at least 1) within quotes. This means we found our first game in the VDF file, so we print the line and want our next line to print no matter what. We only want to print once, so we use `next`. `n=1` is the key to our next pattern match, to know when to stop reading.

The fifth line, `n&&/^\t\t\t\t}$/{n=0;f=0} ; n' "$1"`, Contains two separate actions. The first is `n&&/^\t\t\t\t}$/{n=0;f=0}` which says if we find a closing bracket (this closes our "Apps" section) to set `n=0,f=0` which means we won't do anything else until we find another `"Apps"` section. Since that shouldn't be possible, this means the script is effectively done.

The second part of the fifth line, simply `n`, says to print the record if `n` is set. This will be true after we find our first game in the `"Apps"` section and print until we trigger the preceding pattern.
## More awk
```
awk '/^\t\t\t\t\t"[0-9]+"$/ {split($0,a,"\"");
    print > "/var/tmp/Steamy_Cats/fragments/"a[2];next}
    {print >> "/var/tmp/Steamy_Cats/fragments/"a[2]}' <<< "$apps_section"
```
## Even more awk
```
      awk '{print $1 "," $2}' | awk -F',' 'BEGIN {v[0]="Borked";v[1]="Bronze";
      v[2]="Silver";v[3]="Gold";v[4]="Platinum"} { list[$2]=$2 }
    /Borked/ { total[$2]+=$1 }
    /Bronze/ { total[$2]+=$1 ; sum[$2]+=($1*1) }
    /Silver/ { total[$2]+=$1 ; sum[$2]+=($1*2) }
    /Gold/ { total[$2]+=$1 ; sum[$2]+=($1*3) }
    /Platinum/ { total[$2]+=$1 ; sum[$2]+=($1*4)}
    END { for(game in list)
    printf "\t\t\t\t\t\t\t\"302\"\t\t\"PDB MEAN %s\"\n",
    v[int((sum[game]/total[game])+.5)] >> "/var/tmp/Steamy_Cats/fragments/"game }'
```
