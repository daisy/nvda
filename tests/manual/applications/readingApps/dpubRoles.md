# Testing dpub roles

According to this [document from the DAISY Consortium knowledge base](https://kb.daisy.org/publishing/docs/html/dpub-aria/index.html)):

> The publishing roles are intended to improve the usability of publications both by providing assistive technologies (AT) with additional information about important structures and by ensuring that common publishing markup idioms are accessible.

The purpose of this guide is to describe how to test how dpub roles are reported by NVDA.

## Setting dpub roles level in NVDA configuration

1. Open the Document Formatting dialog (`NVDA+control+d).
1 Select a level to report dpub roles.
1. Press OK to close the dialog and accept the desired level.

Alternatively, assign a gesture to the dpub level command from the Input Gestures Dialog.

## Using the Dpub Roles Testing Material

1. Download the [epub or XHTML documentation to test dpub roles](https://github.com/daisy/transitiontoepub/tree/main/dpub-aria-testing/content).
1. Open one of those documents, and check that NVDA reports each dpub role as expected, according to the dpub role level configured in NVDA.
