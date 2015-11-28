# A collection of idea to improve GSdx OGL

The list is already too long! Various items require an investigation. Potentially there are severals bad ideas.

---

Uniform improvement (AKA Constant Buffer)
- [ ] Merge all VS/FS cb into a single buffer
- [ ] Move TextureScale uniform from VS to FS CB
- [ ] Replace vs_cb.Vertex_Scale_Offset by a glUniform call
- [ ] Or merge vs_cb into fs_cb (reduce bind but increase slightly the size of uniform buffer)
- [ ] Investigate the packing of FS uniform. Cost extra multiplication on shader but can help to uses others API possibility (glUniform, pre compute WH). Low priority.
* Fog Color
* Aref
* Fbmask ?
* TA
* Af ?

---

Texture upload improvement:
- [ ] Create a dedicated path for palette (create/upload)
* Allow to use 1D texture (save 2/8(LTF) move instructions in shader)
* PBO is maybe not efficient for a small size
- [ ] Create a pool of palette texture to avoid driver synchronization
- [ ] Or uses a big texture buffer (in conjunction of TexBufferRange)

---

Texturing improvement:
- [ ] Absolute coordinate
* WMS/WMT >= 2 | all ?
* TexelFetch vs Renormalization ?
- [ ] clamp(x, 0, 1) is free on shader so we could use 2 textures sampler (linear/nearest)
- [ ] Interpolation factor (upscaling context)

---

Texture Cache improvement:
- [ ] Handling of AEM
- [ ] Bypass texture lookup for Read-Write RT effect
- [ ] Support mipmap
- [ ] Support area notion instead to rely only on the start block address
- [ ] Detect 8 bits shuffling (1 page and @RT == @TEX). Note it seems pages are consecutive, try to do it in one pass (save 100 draw call by effect).

---

Depth effect improvement:
- [ ] Conversion of 16 bits depth into 16 bits color
- [ ] Allow to read back depth from GPU to EE mem
- [ ] Allow to sample Depth from TFX shader rather than to do a preliminary conversion.

---

Anti Aliasing
- [ ] Remove custom resolution
- [ ] Rename upscaling as SSAA
- [ ] MSAA vs adaptive MSAA/SSAA vs full SSAA (upscaling)

---

GLSL4 improvement
- [ ] mix between integer => GL_EXT_shader_integer_mix
- [ ] bit field operation (bfe/bfi) => GL_ARB_gpu_shader5
- [ ] output both uv & st from the VS (to reduce shader permutation)
- [ ] unscale point in GS (avoid scaling issue with point rendering)

---

General architecture
- [ ] GL3 / GL4 separation?
- [ ] Global variable for s_n (greatly help debug)
- [ ] GLES3.2 investigation status (might worth to wait Mesa)?


---

Future
- [ ] ARB_shader_stencil_export to support accurate DATE
- [ ] ARB_fragment_shader_interlock to support accurate DATE/blending?