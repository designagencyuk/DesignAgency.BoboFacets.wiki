# Getting Started
Once you have installed the package via Nuget you are now ready to start building your facets.

## Building your browser

To tell the framework about your facets you need start by creating your own browser. To do this simply create a new class that inherits from `BaseBrowser` and implement the required properties and methods.

    public class MyBrowser : BaseBrowser
    {
        public override IEnumerable<IFacetField> FacetFields => new List<FacetField>() { new FacetField("category", "Category", true) };

        public override string SearchProvider => "ExternalSearcher";

        public override string IndexProvider => "ExternalIndexer";

        public override SortField[] DefaultSort => new[] { new SortField("sortOrder", SortField.INT, false) };
    }

* The `FacetFields` property is what describes the different facets you have. OOTB we supply a basic implementation of this, which supports simple & multi value facets in the form of a CSV, Umbraco tags json & nuPickers json. You can also create your own for custom scenarios.
*  `SearchProvider` & `IndexProvider` tells the framework which searcher and indexer to use.
* `DefaultSort` is the default sort field(s) to use when browsing.

Once you have created your class you are now need to rebuild your index to ensure your facets have been processed.

## Using your browser

You can access your browser through the BrowseManager:

    var browser = BrowseManager.Browser<MyBrowser>();

Once you have your browser you then need to build your browse request by letting it know what facets the user has selected
    var browserRequest = browser.ConvertBrowseRequest(Request.QueryString.AllKeys.SelectMany(Request.QueryString.GetValues, (k, v) => new KeyValuePair<string, string>(k, v)).ToList());
