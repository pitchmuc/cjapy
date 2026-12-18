# Release info

This page will give you the change that are occuring when a new version has been published on pypi.
The changes have been tracked starting version 0.1.0

## 0.3.2
* Adding pagination support for `getTags` method in `CJA` class.
* Adding the segments methods (`getSegments`, `getSegment`, `createSegment`, `updateSegment`, `deleteSegment`, `validateSegment`) and deprecating the old filter methods.
* Fix `getUsers` method
* Fix `createTags` method to reject non-list payloads.
* Fix `validateProject` method to accept both dictionary and JSON file path as input.
* Fix `deleteTags` method to use documented query parameter names.
* Fix `getTags` method to correctly handle array responses and pagination.
* `getMetrics` and `getCalculatedMetrics` with `output="raw"` now return the list of all pages instead of the last page's response.
* `createCalculatedMetric`, `validateCalculatedMetric` and `updateCalculatedMetrics` accept a JSON file path as well as a dictionary.
* Fix `createDateRange` method to use POST.
* Fix `getReport` to keep the request's `countRepeatInstances` setting unless the argument is given.
* Fix `updateDateRange` in `RequestCreator` when the request has no date range yet.
* Fix `to_csv` and `to_json` in `Workspace` class.
* Packaging: the `pathlib`, `pathlib2` and `pytest` packages are no longer installed with cjapy. `pytest` moves to the `test` extra. Python 3.10 or later is required.
Patch: 
* Fixing the workspace manager requirement

## 0.3.1
* Packaging only: fix the dependency on the `deprecation` package and remove the `PyJWT` package (see 0.3.0 patch notes).

## 0.3.0
* changing the `setDimension` method in `RequestCreator` to `setDimensions` to support multiple dimensions at the same time
* Adding the capability to import multiple config files and save them as different class instances.
  * configure method can now take an optional parameter: `return_object`
  * importConfigFile can now take an optional parameter: `return_object`
* Removing JWT references and support for JWT configuration file.
* More robust handling of issues related to connection errors and over-usage of the API. Refactor of the connector module.\
Patch:
* Fix dependency issues with`deprecation` package and remove the `PyJWT` package.

## 0.2.4
* adding the `getUsers` method
* adding the `getAssetCount` method
* better support for STATIC_ROW in `RequestCreator`\
Patch:
* Fixing multi static row issue in `RequestCreator`.
* Adding more information on the the connections via updated expansion method.
* adding the `getSharedComponentsMatrix`[documentation](./cja.md#getSharedComponentsMatrix)
* Adding debugging information when token retrieval is failing in `token_provider.py`

## 0.2.3
* adding the `getPersonProfiles` method
* adding the `getFreeformTable` method
* adding attribution model possibility to addMetric in `RequestCreator`
* adding `setDateRange` method in `RequestCreator`
* supporting adhoc filter in `RequestCreator`

## 0.2.2

* fixing issue on `Project` class for specific project with dynamic filtering
* supporting Guided Analysis on `Project` class\
Patch:
* Changing Oauth V2 to V3
* Accepting more elements as credentials
* Fixing some edge cases of `findComponentUsage`
* Adding more parameters for `createDataView` methods
* Fixing `updateCalculatedMetric`
* Fixing the `setSearch`\

## 0.2.1

* requestCreator can now set `setSearch` and `removeSearch`
* avoiding modifying initial request from `getReport` 
* fixing report output decryption from `getReport`
* adding throwing an `TimeoutError` when API Gateway of CJA is not responding.\
Patch : 
* Fixing `breakdown` method in `Workspace` class to support when result is coming from search.
* Adding the `isIn` parameter for projects.

## 0.2.0

* adding support for Oauth Server to Server configuration file
  * adding support for `createConfigFile`
  * adding support for `importConfigFile` and `configure`
* moving to pyproject.toml release

## 0.1.1

* adding the `getConnections` and `getConnection` methods
* fixing the `getMetrics` and `getMetric` methods.

## 0.1.0

Release of the beta state for the API wrapper.
Realease information:
* Support all methods from the CJA API documentation [documentation](./main.md)
* Adding `RequestCreator` module and class to prepare report statement [documentation](./requestCreator.md)
* Adding `Workspace` module and class to read report result [documentaton](./workspace.md)
* Adding Project methods and advanced use-cases [documentation](./projects.md)
* Adding a [getting started documentation](./getting_started.md)
* Adding a logging capability [documentation](./logging.md)\
Patch:
* Adding more information when retrieving the Projects
* Fixing reporting issue with dynamic filters in Workspaces. 