Welcome to the translations wiki!
=================================

About
-----

This organization and repositories are for people who would like to help translate the interface of AROS to the supported languages.

You will find some information about the process, and what is required on this page.

Naming Convention
-----------------

AROS is distributed on various filesystems, which unfortunately causes problems with the original behaviour of storing files in their native language name. Because of this it was agreed to use Latin/English names for the language/country files when storing them on disk or in AROS.  All files that use a languages base name, must be encoded using the default encoding for that language - aditional encodings need to use a unique name to distinguish them properly, and so they can be properly handled.

e.g.

| translation name        | encoding          |
|-------------------------|-------------------|
|norwegian.ct             | ISO-8859-1 encoded|
|norwegian_iso-8859-15.ct | ISO-8859-15 encoded viariety of the language.|

Encodings
---------

AROS uses the default encodings AmigaOS used for its translations. Please only use characters available in those
encodings to ensure files are properly handled on github, and in the AROS build system.

| translation name        | encoding          |
|-------------------------|-------------------|
|*.cd                 |default English (American) ISO-8859-1|
|||
|||
|albanian.ct          |encoding = ISO-8859-1|
|catalan.ct           |encoding = ISO-8859-1|
|danish.ct            |encoding = ISO-8859-1|
|dutch.ct             |encoding = ISO-8859-1|
|faroese.ct           |encoding = ISO-8859-1|
|finnish.ct           |encoding = ISO-8859-1|
|french.ct            |encoding = ISO-8859-1|
|german.ct            |encoding = ISO-8859-1|
|irish.ct             |encoding = ISO-8859-1|
|icelandic.ct         |encoding = ISO-8859-1|
|italian.ct           |encoding = ISO-8859-1|
|norwegian.ct         |encoding = ISO-8859-1|
|portuguese.ct        |encoding = ISO-8859-1|
|spanish.ct           |encoding = ISO-8859-1|
|swedish.ct           |encoding = ISO-8859-1|
|||
|||
|bosnian.ct           |encoding = ISO-8859-2|
|croatian.ct          |encoding = ISO-8859-2|
|czech.ct             |encoding = ISO-8859-2|
|hungarian.ct         |encoding = ISO-8859-2|
|rumanian.ct          |encoding = ISO-8859-2|
|slovak.ct            |encoding = ISO-8859-2|
|slovene.ct           |encoding = ISO-8859-2|
|||
|||
|Polish language files are stored as ISO-8859-2 but used as AmigaPL|
|polish.ct            |encoding = ISO-8859-2|
|||
|||
|maltese.ct           |encoding = ISO-8859-3|
|turkish.ct           |encoding = ISO-8859-3|
|||
|||
|estonian.ct          |encoding = ISO-8859-4|
|latvian.ct           |encoding = ISO-8859-4|
|lithuanian.ct        |encoding = ISO-8859-4|
|||
|||
|bulgarian.ct         |encoding = ISO-8859-5|
|macedonian.ct        |encoding = ISO-8859-5|
|serbian.ct           |encoding = ISO-8859-5|
|ukrainian.ct         |encoding = ISO-8859-5|
|||
|||
|Russian  language files are stored as WINDOWS-1251 but used as Amiga-1251|
|russian.ct           |encoding = WINDOWS-1251|
