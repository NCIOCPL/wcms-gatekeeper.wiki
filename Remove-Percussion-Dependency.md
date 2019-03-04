# Background

The [CancerGov digital platform](https://github.com/NCIOCPL/cgov-digital-platform) effort replaces the Percussion CMS with Drupal. Part of this effort has the CDR send Cancer Information Summaries and Drug Information Summaries directly to the CMS.

One proposal is for the CDR to continue sending data to GateKeeper as it does today, however that will require changes to GateKeeper in order to stop sending data to the Percussion CMS while still signaling successful processing to the CDR.

(This relates to [issue #825](https://github.com/NCIOCPL/cgov-digital-platform/issues/825) in [The Cancer.gov Digital Communications Platform](https://github.com/NCIOCPL/cgov-digital-platform) project.)

## Cancer Information Summaries

Leave data extract and database update intact, but skip render and save to Percussion.
Disable publish preview.

* `SummaryPromoter` (Core\DocumentManager\Promoters\SummaryPromoter.cs)
  * In `PromoteToStaging()`, remove call to `target.DocumentRenderer.Render()`
* `SummaryStandardDataAccessWrapper` (Core\DataAccess\DataAccessWrappers\SummaryStandardDataAccessWrapper.cs)
  * In `SaveDocument()`, remove using block for `CancerInfoSummaryProcessorStandard`.
  * In `PromoteToPreview()`, remove using block for `CancerInfoSummaryProcessorStandard`.
  * In `PromoteToLive()`, remove using block for `CancerInfoSummaryProcessorStandard`.
  * In `RemoveFromLive()`, remove using block for `CancerInfoSummaryProcessorStandard`.
  * In `PromoteToLiveFast()`, remove using block for `CancerInfoSummaryProcessorStandard`.
* `SummaryDocumentPreview` (Core\DocumentManager\PublishPreview\SummaryDocumentPreview.cs)
  * Replace body of `ProcessPreview()` with `throw new NotImplementedException();`

## Drug Information Summaries

Leave data extract and database update intact, but skip render and save to Percussion.
Disable publish preview.

* `DrugInfoSummaryPromoter` (Core\DocumentManager\Promoters\DrugInfoSummaryPromoter.cs)
  * In `PromoteToStaging()`, remove call to `drugRender.Render()`
  * In `PromoteToStaging()`, remove using block for `DrugInfoSummaryProcessor`.
  * In `PromoteToPreview()`, remove using block for `DrugInfoSummaryProcessor`.
  * In `PromoteToLive()`, remove using block for `DrugInfoSummaryProcessor` for `Export` path.
  * In `PromoteToLive()`, remove using block for `DrugInfoSummaryProcessor` for `Remove` path.
  * In `PromoteToLiveFast()`, remove using block for `DrugInfoSummaryProcessor` for `Export` path.
  * In `PromoteToLiveFast()`, remove using block for `DrugInfoSummaryProcessor` for `Remove` path.
* `DrugInfoSummaryDocumentPreview` (Core\DocumentManager\PublishPreview\DrugInfoSummaryDocumentPreview.cs)
  * Replace body of `ProcessPreview()` with `throw new NotImplementedException();`

## Media (Image and Audio files)

~~Leave data extract and database update intact, but skip render and save to both the file system and Percussion.~~

* ~~MediaPromoter (Core\DocumentManager\Promoters\MediaPromoter.cs)~~
  * ~~Remove `ApplyMediaProcessor()` method.~~
  * ~~In `PromoteToStaging()`:~~
    * ~~`Export` path:~~
      * ~~Remove call to `MediaRenderer.Render()`.~~
      * ~~Remove using block for `MediaProcessor`.~~
    * ~~`Remove` path:~~
      * ~~Remove using block for `ImageMediaQuery`.~~
      * ~~Do **NOT** remove block for `MediaQuery`.~~
  * ~~In `PromoteToPreview()`:~~
    * ~~`Export` path:~~
      * ~~Remove using block for `MediaProcessor`.~~
    * ~~`Remove` path:~~
      * ~~Remove using block for `ImageMediaQuery`.~~
  * ~~In `PromoteToLive()`:~~
    * ~~`Export` path:~~
      * ~~Remove using block for `MediaProcessor`.~~
    * ~~`Remove` path:~~
      * ~~Remove using block for `ImageMediaQuery`.~~
  * ~~In `PromoteToLiveFast()`:~~
    * ~~`Export` path:~~
      * ~~Remove using block for `MediaProcessor`.~~
    * ~~`Remove` path:~~
      * ~~Remove using block for `MediaProcessor`.~~
      * ~~Remove using block for `ImageMediaQuery`.~~
* ~~Remove `ImageMediaQuery` class.~~