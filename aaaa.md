from crewai_tools import FirecrawlScrapeWebsiteTool

# 保存原始 run 方法
_orig_run = FirecrawlScrapeWebsiteTool.run

def _patched_run(self, url, **kwargs):
    # 忽略所有多余参数，直接调用原 run
    return _orig_run(self, url)

# 应用补丁
FirecrawlScrapeWebsiteTool.run = _patched_run


import patch_tools
