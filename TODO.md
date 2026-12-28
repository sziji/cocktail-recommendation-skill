# TODO / 功能路线图

The following features are planned, **not yet implemented**. The current cocktail recommendation workflow is unaffected.

以下为计划新增、**尚未实现**的功能，不影响当前调酒推荐流程。

## Planned / 待开发

### Cocktail photo editing / 鸡尾酒照片优化

- [ ] **Photo input / 图片上传**：Accept uploaded JPG/JPEG photos of cocktails the user has prepared. 支持上传用户拍摄的已调制鸡尾酒 JPG/JPEG 原图。
- [ ] **Personal-agent assisted retouching / 个人助理辅助修图**：Adjust exposure, highlights and shadows, lighting balance, white balance, contrast, saturation and color tones. 由 Personal Agent 辅助修图，优化曝光、高光与阴影、明暗层次、白平衡、对比度及色彩。
- [ ] **Photographic filters / 摄影风格与滤镜**：Let the user choose a natural, warm, cinematic, moody, or other photographic look; optionally crop composition and straighten the image. 支持选择自然、暖色、电影感、暗调等摄影风格，并可按需裁剪、校正构图。
- [ ] **Preserve the real drink / 保留真实细节**：Prefer photographic adjustments that retain the actual glass, liquid, garnish and scene; avoid generating or replacing details unless explicitly requested. 优先进行真实照片的光影与调色处理，保留酒液、杯具、装饰等细节，不默认重绘或替换。
- [ ] **Return edited images / 返回修好的图**：Deliver the edited JPG/JPEG (and optionally a preview), keep the original unchanged, and describe the adjustments if useful. 返回可保存的修图结果，保留原图，必要时说明调整内容。

Image editing depends on the host agent's actual image/file capabilities and permissions. The feature is optional and will only run when the user requests it; no automatic publication of photos.

该功能依赖宿主 Personal Agent 的图像编辑及文件交付能力和权限；仅在用户要求时执行，不自动对外发布用户照片。
