* Keys must be accurately defined to match the key definition in an ISAM file exactly.
* Key definitions in repository structures must be declared in the correct sequence, with all access keys defined before any foreign keys.
* If you wish to prevent a particular field from being exposed via Harmony Core services you can add the text HARMONY_EXCLUDE to either the fields user text string or long description field in the repository. You should NOT do this for any fields which are a key segment.
