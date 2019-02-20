<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [Welcome to the Steamy_Cats wiki!](#welcome-to-the-steamy_cats-wiki)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Welcome to the Steamy_Cats wiki!

I am planning on documenting some of the more interesting coding things I do here. This is mainly for myself, so I can know what I did. If it is good information for someone else, that is great as well!

[[My repository of code examples|CodeExamples]] will grow over time.

# Code Flow
```
main() calls the below functions:
  assemble_steam_config()
  check_valid()
  download_proton_db() calls the below functions:
    check_pdb()
  download_store() calls the below functions:
    cleandls()
  find_config() calls the below functions:
    gen_user_menu()
  make_categories() calls the below functions:
    finalize_fragments()
    flag_adult()
    linux_native()
    pdb_mean()
    pdb_mode()
    pdb_unrated()
    rel_date()
    reviews()
    store_flags()
    user_tags()
  parse_args() calls the below functions:
    category_list()
    helpoutput()
  parse_config() calls the below functions:
    community_profile()
    copy_config()
```
