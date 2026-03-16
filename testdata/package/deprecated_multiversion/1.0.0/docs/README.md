# Deprecated Multiversion Package

This package is used as test data to verify that deprecation information from the
latest version of a package is propagated to all other versions in the registry response.

Version 1.0.0 does **not** have a `deprecated` field in its manifest. Version 2.0.0 does.
When querying `/search?package=deprecated_multiversion&all=true`, both versions should
return a `deprecated` field populated with the info from version 2.0.0.
