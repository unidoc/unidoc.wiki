# UniDoc Code Style Guide
The goal with this file is to define what style to follow when contributing to UniDoc.
It can be referenced when reviewing Pull Requests.

It is a work in progress that like the entire project will evolve and improve over time.

## 1. Follow recommended best practices
We generally try to follow
https://github.com/golang/go/wiki/CodeReviewComments
although there are a few exceptions, notably
* We are flexible on the case of acronyms, for example we prefer "Pdf" in type names rather than "PDF", or "Id" rather than "ID"
* Type names in unidoc should be explicit as the PDF standard has a plethora of data models that would get cluttered if trying to abbreviate each one. We believe we are following the approach of keeping it as simple as possible but no simpler than that.

## 2. Use goimports.
Run goimports to clean up imports and formatting within the entire project.

## 3. go test passing at all times

That is:

```go test -v github.com/unidoc/unidoc/...```

should pass (without exception).

## 4. go vet returning 0 issues
Go vet should be passing at all times.
That is:

```go vet github.com/unidoc/unidoc/...```

should not return any issues.

## 5. golint not be regressing.
Over time we hope to be fully (or mostly) compatible with golint, i.e. golint returning as few issues as possible.
In a few cases we may filter the output of golint.

Ensure that golint issue count is not increasing on new contributions. I.e.
```golint github.com/unidoc/unidoc/... | wc -l```
should be equal or lower.

**TODO: List exceptions and update golint command with exclusions (using grep -v).**


## 6. Test coverage.
All code should have test coverage, aiming for 90% coverage, although flexible depending on complexity. We try to be practical: No need to test every single getter and setter.

> TODO: Add a command to automatically check test coverage for PRs.

In addition we 

## 7. Keep PdfObject type conversions simple.
Use utility functions when converting PdfObject's to specific type and minimize use of TraceToDirectObject.
**(Applies to v3 only)**

In v3 we have added type conversion functions that also perform tracing. Thus mostly eliminating the need to use  TraceToDirectObject.

**TODO: Add a list of the new methods**

## 8. License header in each go file
Ensure that the license header is present in the beginning of each go file before the package name.
Should start with:
```
/*
 * This file is subject to the terms and conditions defined in
 * file 'LICENSE.md', which is part of this source code package.
 */

package ...
```

## 9. Avoid use of dot imports in new code.
Our goal is to eliminate use of dot imports in the code base over time.
While dot imports between the model and core package are safe as we fully control both
namespaces, it is not a recommended practice and will be refactored out progressively.

This also helps making the interface of the core package simple so that code without
dot import can be readable and simple to work with.
