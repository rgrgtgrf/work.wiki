from crewai_tools import FirecrawlScrapeWebsiteTool

_orig_run = FirecrawlScrapeWebsiteTool.run

def _patched_run(self, url, **kwargs):
    return _orig_run(self, url)
FirecrawlScrapeWebsiteTool.run = _patched_run


import patch_tools
