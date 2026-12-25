# Organization profile

GitHub displays `profile/README.md` on the public organization page. The banner is `profile/forge.svg`. Keep links usable from the organization root and check that linked repositories are publicly accessible. Keep private project names, internal notes and credentials out of both files.

After edits, run `git diff --check` and `python3 -c "import xml.etree.ElementTree as ET; ET.parse('profile/forge.svg')"`. Preview the Markdown and banner together before publishing.
