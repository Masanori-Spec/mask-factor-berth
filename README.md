# MaskFactorBerth

[配布ZIPをダウンロード](./MaskFactorBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Make approved layer-mask templates consistent across small GIMP artwork variants without changing their exact alpha products.**

Example: five color variants of a 24×16 badge each have a slightly different mask / paint-alpha split. Normalize them to two approved masks while preserving every RGB byte, every A×M product and 174 locked paint-alpha cells. The resulting XCF retains five editable masked layers. Existing work is never overwritten.

This is an offline CLI, not a GIMP plug-in or a general XCF editor. Masks in the output are independent editable copies, not linked layers. The number of distinct mask rasters falls from 5 to 2 in the example; that is not a promise of storage reduction.

## Requirements

- Python 3.10+ (core solver uses only the standard library)
- Optional installed GIMP 3 with Python batch support and gimp-console (tested with 3.0.4)
- Pillow and ReportLab only for regenerating the overview; Poppler optional for viewing it
- No network, account, audio or fee

## Try the included sample

    python3 mask_factor.py plan examples/badge.json plan.json
    python3 mask_factor.py apply examples/badge.json plan.json revised.json
    python3 gimp_bridge.py apply examples/badge.json plan.json revised.xcf

Each output must be new. Open revised.xcf in GIMP and toggle the five layers. Prebuilt files are in proof/badge.before.xcf and proof/badge.after.xcf.

## Work from a compatible source

    python3 gimp_bridge.py scan original.xcf extracted.json

The scan extracts a **new derivative contract** with full layer RGB / alpha bytes and distinct mask bytes. Copy the extracted JSON to an approved spec, insert approved masks in the masks array, set each layer's allowed IDs, alpha locks and edit cap. The scanner defaults to allowing all extracted mask rasters; narrow the allowed lists before planning. Run plan, inspect its candidate rejection reasons and decision arrays, then apply using the commands above. The XCF output is rebuilt from that JSON snapshot; it does not modify or mirror arbitrary XCF document state. The source-bound plan must exactly match a recomputation against the supplied spec.

### Supported contract

Width/height 1..64, up to 12 full-canvas RGBA8 layers, up to 10 unique mask raster templates. Bytes are lowercase hexadecimal, row-major top-left, RGB interleaved; alpha and mask one byte per pixel. Layer list is top-to-bottom. Each mask has id and pixels. Each layer has:

- id, label, visible, rgb, alpha, mask (existing mask ID);
- allow (explicit approved template IDs);
- lock_alpha (zero-based pixel indices; RGB is always locked);
- max_alpha_edits (count, 0..width×height);
- alpha_weight, mask_weight (integer 0..1000).

A source may use an existing mask that is not allowed for the revised layer. For every pixel solve A'×M'=A×M over integer byte values. If the proposed mask is zero and the old product is zero, retain A. Otherwise there must be an exact byte quotient. No tolerance or approximation is accepted. If a layer has no permitted candidate, report HOLD and do not build a derivative. For READY, choose lexicographically: minimum number of distinct template IDs, weighted total absolute byte edits, number of alpha cells edited, then mask-ID tuple.

Native support: 8-bit **linear** RGB images, plain raster layers with alpha, full canvas offset (0,0), Normal mode, 100% layer opacity, linear composite space, union composite mode, Auto/linear blend space, enabled and not shown masks, no custom assigned profile/channels/paths/filters/groups/text/content-locked layer or mask. The scanner maps GIMP's paint alpha lock to all pixel indices. It does not transfer editing-state locks, layer IDs, selection, guides, metadata, color profile, parasites, arbitrary XCF state, history, or group/effect semantics to a new document. Retain and work from your original source. Scan will refuse certain unsupported XCFs rather than silently interpreting them.

### Why not just Transfer layer alpha?

GIMP already has transfer-alpha and apply-mask operations, which are useful for one layer. This solver chooses among explicitly approved shared mask templates **jointly**, preserving existing paint-alpha locks and exact alpha products, with a finite optimum and candidate rejection reasons. It does not replace existing GIMP operations or claim novelty. Unlike LayerWindowBerth, it never crops or repacks resources; this is about mask / alpha factorization. Unlike FringeHarbor, it leaves raw RGB unchanged including hidden RGB. No shape inference, segmentation, or new art generation.

### Verification

See VERIFICATION.md and METHODS.md. The native GIMP test enumerates the 65,536 byte alpha/mask combinations and checks rounding, reopens actual XCF files, checks their raw bytes and compares projections with three backgrounds. The proof does not establish exact rendered equivalence for all other GIMP configurations, especially higher precision, different blend modes/profiles, effects, filters or large layered documents. Exact A×M preservation avoids merely matching the rounded alpha byte, but actual compositing uses finite precision. GUI interaction and other OS versions are untested.

    bash tests/verify_release.sh /absolute/path/to/new-proof-dir

MIT; synthetic artwork only.
