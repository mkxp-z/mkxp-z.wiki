# Changing macOS Dependencies

If you need to change the list of libraries that mkxp-z links with on macOS, and you don't have a macOS system available to run Xcode on, you can use [pbxproj](https://github.com/kronenthaler/mod-pbxproj) on Linux or Windows to make the edits. As an example, the following Bash script is what I used to add libjxl:

```
#!/usr/bin/env bash

set -euo pipefail

# Show the existing libs
for TARGET in Z-intel Z-universal Z-steam Z-steam-universal
do
	pbxproj show --target "${TARGET}" ./ -f
done

echo ""
echo "*** Adding files now..."
echo ""

# Add the new libs
for LIBRARY in libjxl_dec.a libbrotlidec-static.a libbrotlicommon-static.a libhwy.a
do
	pbxproj file --target Z-intel --target Z-steam ./ "Dependencies/build-macosx-x86_64/lib/${LIBRARY}" --weak --tree "<group>" --parent Intel
	pbxproj file --target Z-universal --target Z-steam-universal ./ "Dependencies/build-macosx-universal/lib/${LIBRARY}" --weak --tree "<group>" --parent Universal
done

echo ""
echo "*** Done adding files."
echo ""

# Show the result
for TARGET in Z-intel Z-universal Z-steam Z-steam-universal
do
	pbxproj show --target "${TARGET}" ./ -f
done
```