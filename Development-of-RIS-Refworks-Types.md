We began development by cloning the Summon_Refworks gem found here:

https://github.com/summon/summon-refworks.rb

The original thought was to factor out any Refworks-specific formats and language, and make the gem generic for any type of Summon citation export format. However, this ended up being significantly more challenging than initially thought, so instead, we ended up duplicating the functionality over for RIS and Endnote formats.

Ultimately, this meant making the following changes:

1. Duplicating `lib/summon/refworks.rb` into `lib/summon/ris.rb` and `lib/summon/endnote.rb`
2. Change all references in file from refworks to associated export type
3. Duplicating `lib/summon/mappings.rb` to be content-type specific:
  * `lib/summon/ris_mappings.rb`
  * `lib/summon/endnote_mappings.rb`
  * `lib/summon/refworks_mappings.rb` (duplicate of original)
4. Duplicate `lib/summon/RT.yaml` to match other content-maps:
  * `lib/summon/ris_content_types.yaml`
  * `lib/summon/endnote_content_types.yaml`
  * `lib/summon/refworks_content_types.yaml` (duplicate of original)

Now all of these functions are available for use. However, you still need to call them from the actual projects they'll be used, like Quicksearch:

1. Add `summon/ris` (or whichever) to associated controller (in this case, SpectrumController)
2. Add MIME types as necessary (we added `application/ris` for Endnote, for example, to `config/initializers/mime_types.rb`
3. Add routes for `spectrum/ris` and `spectrum/refworks` (or any others) to your `config/routes.rb`
4. Create method in SpectrumController which allows controller to respond to those format types, such as `ris` or `refworks`. Collect the ID's of documents using `params` and then exporting to format type of `ris` or `refworks` for instance, will allow the controller to respond to the proper type.

Changes can be found here: https://github.com/yalelibrary/search-frontend/pull/699/files

## TODO:

Tests have not been changed since features were added, so tests either need to be added or modified. Certainly before this gem would be released to the public, but also probably best to do this anyway.