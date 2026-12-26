# StlColorBerth 1.0

[配布ZIPをダウンロード](./StlColorBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Recover explicit binary STL facet colors into an ordinary, editable vertex-color PLY, without welding color seams.**

Some legacy STL files repurpose their final two bytes per triangle as RGB information.
The two popular nonstandard conventions, VisCAM/SolidView and Materialise Magics,
have opposite high-bit meanings and red/blue order. Guessing can turn a colored part
into the wrong colors or omit face colors entirely. StlColorBerth requires the source
dialect to be named explicitly and preserves the original triangular soup, normal
fields, face order and reversible source byte information.

## Use

Core: Python 3.10+, standard library only. Optional native approval uses already
installed VTK, Assimp shared library, Blender (background CLI) and Pillow for
overview regeneration. Tested on Linux, no network, installation or account.

    python3 -B stlcolor.py convert examples/input/02-magics-seam.stl my-result --dialect magics
    python3 -B stlcolor.py restore my-result/colored.ply my-result/receipt.json recovered.stl
    python3 -B native.py examples/input/02-magics-seam.stl my-proof --dialect magics

For registered synthetic input batches, pass examples/input instead of a file.
Use fresh output directories/files; source is never overwritten. Exit 0 = all
requested conversions verified, 2 = HOLD, 1 = execution error. A structure-only
receipt has STRUCTURE_EXACT, not actual app approval. Native result stores
each case in a subfolder: only NATIVE_APPROVED supplies colored.ply,
restore.json and restored.stl (exact reconstructed source). The native receipt
records each decoder separately. See examples/native/02-magics-seam.
A HOLD or incomplete execution supplies no native-approved PLY.

Blender: import the PLY with Merge Vertices disabled and choose sRGB or Linear
according to the source color-code workflow. The imported Col point color
attribute can be inspected under Mesh data > Color Attributes; for viewing,
use a color-attribute-aware material or the Solid viewport's attribute color.
This PLY supplies color attributes, not a shader or material. These old STL
extensions do not specify a standardized color profile; choosing the import
space is the user's responsibility.

## Exact supported subset

Binary little-endian STL, exact byte length 84+50N, 1..500,000 faces (native
gate up to 20,000 per case). Finite float32 coordinates (abs<=1e6) and supplied
nonzero unit normals aligned with ordered triangle cross-products under
explicit bounded rational criteria in docs/METHOD.md. Nondegenerate
triangles; no unit/weld/winding corrections or general solid/print validation.
An STL header may begin with solid; binary length controls interpretation.

- VisCAM/SolidView: every face must have bit 15 set; high/middle/low 5-bit
  lanes are R/G/B. Zero high bit is undefined face color, not black.
  No COLOR= header because it conflicts with this selected dialect.
- Magics: unique literal COLOR= followed by four bytes RGB/A fully within the
  80-byte header, alpha255 only. Bit 15 clear encodes low/middle/high lanes
  R/G/B; bit 15 set takes header RGB, with lower bits retained for restore.
- Stop on missing/duplicate/ambiguous header, conflicting convention, any
  MATERIAL= extension, nonopaque header, undefined VisCAM face color,
  malformed/truncated file, invalid floats, normals or triangle. No auto
  detection or heuristic color guesses.

Each 5-bit code maps through nearest 8-bit code round(v*255/31), a one-to-one
32-code mapping; the original header RGB8 is copied unchanged. This is
reversible **code** mapping, not identical continuous intensity/colorimetry.
No profile or material is invented. Each triangle has 3 independent PLY points,
each with its own original float32 xyz and copied facet normal plus repeated
face RGB. Faces remain in order. Identical positions with different colors do
not share a vertex; the target has triangle-soup topology (no mesh welding).
Raw position/normal bytes and winding remain exact. Signed zero is retained
in the file; native geometric comparison is numerical float equality.

Recovery requires the original emitted PLY plus its unmodified receipt.
The receipt contains the raw 80-byte source header and every packed attribute
word; after verifying PLY SHA-256, face layout, colors and repeated normal
fields, the tool reconstructs the entire STL and checks its source SHA-256.
This is a recovery sidecar, not sanitization or cryptographic provenance.
Headers may contain arbitrary source text, so treat the receipt like the source.
An imported/re-exported or edited PLY will not pass the original byte hash.

## Native verification and measured results

Actual VTK 9.3.1 STL/PLY and Blender 4.3.2 STL/PLY imports compare oriented
source triangles and target XYZ/face/color association. VTK target normal
and RGB arrays are exact. Assimp 5.4.3 C API reads target PLY RGB floats
(within 1e-6 of code/255). Blender sRGB and Linear imports both recover all
8-bit codes in the corresponding import space (error < half an 8-bit code);
custom normal components must match within 2e-4. A real .blend save/reopen
must recover the exact Blender snapshot. The temporary .blend is not shipped,
and has no sounds, movieclips or speaker objects. Actual source Assimp color
absence or mismatch is reported as diagnostics: the goal is to recover the
explicit dialect semantics, not preserve a faulty reader's color result.

30 synthetic STL files, 12 native-approved (5 VisCAM, 7 Magics), 17 structural
holds, 1 native hold. Approved 149 triangles, 447 corners, 19 positions shared
by differently colored corners, 7,152 original float32 coordinate/normal bytes
and 8,458 restored STL bytes byte-identical. All 447 expected RGB8 codes were
recovered in VTK, Assimp and both Blender import modes and Blender reopen.
Max Blender sRGB float error 7.0712e-5, Linear error 2.9e-8, normal component
delta 0 in tested cases. Floating-point color representation in Blender is
not asserted to be binary identical to uchar codes.

Source VTK and Blender exposed no vertex RGB on all 12 approved source
STLs. The same source files in Assimp had correct VisCAM vertex colors for
tested VisCAM, but Magics vertex RGB differed for 216 corners across 5 cases;
2 Magics cases had no vertex color array (a material may still exist).
In 02-magics-seam, the original native Assimp reads blue/black instead of
the declared red/blue. Candidate PLY in all three native readers returns the
expected red and header blue code. That is the scoped compatibility
benefit, not a universal claim about all STL importers. The overview displays
actual decoded RGB swatches, not a rendered/material-managed appearance.

The 11-coincident-face case has two identical-position triangles of different
colors. The PLY retains both in all target readers, but Blender's source STL
import collapsed the source to one face. The strict native baseline rule
therefore holds the case; no approved PLY is delivered. The structure-only
case still round-trips mathematically.

Independent tests: all 131,072 dialect/word combinations, 98,304 defined
word interpretations and 32,768 undefined VisCAM words withheld; 32/32
recoverable code mapping; 950 seeded files, 5,690 facets, 5,205 shared-color
seam positions on independent PLY record/byte comparison; 12 deliberate
corruption controls rejected. All data in examples generated locally;
no third-party geometry, music or assets. See docs/SOURCES.md and
docs/METHOD.md, examples/oracle.json and examples/native/summary.json.

    bash tests/verify_release.sh replay-proof

Regenerates synthetic input, independent word/layout oracle, actual native
reader/reopen outputs, exact restored STL, visual swatches and CLI controls,
checking archive file contents byte-for-byte. No display server or account
required. No further guarantee for other consumers, future versions, different
import options, shader, physical appearance, 3D printing or arbitrary STL.

MIT. External applications/libraries are not bundled. Dependency notices in
licenses and docs/SOURCES.md.
