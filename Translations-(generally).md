The primary interface for translating strings is the class InternationalStrings, which
is mostly a hash table containing key/translation pairs.   In most cases, the key is
the english string, and the translation (for English) is a copy of the string.

The main access method for the translations is s.get("key"), or for more complex
cases, s.get("key",parameter1, parameter2...).  

Blocks of translatable strings are usually packaged into a putStrings() method
in the constants for a particular game.

At runtime, translations for the current language in the app are loaded from Language.jar,
not from the actual database.

UploadStrings collects all the translatable strings (and their English translations) and uploads them to the database.  
DownloadLanguages extracts the translations for all languages, and positions them to be built into Language.jar and incorporated
into Language.res (for the codename1 branch)

There's a web based interface to maintain the translations,  /cgi-bin/translation.cgi  

