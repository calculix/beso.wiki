Full (not removed) elements may be slightly stuck to the domain face because elements on a straight mesh boundary could be more efficient than elements along an algorithm created bumpy boundary.

Elements in ELSET are loaded to algorithm domains only if their numbers are listed. Link to other ELSET is ignored except EALL, which loads all supported types of elements.

Centers of gravity of 2d elements ignore shell offset. It does not change mesh but influences  filtering during optimization.

If loaded elements are in the optimization domain, they might be completely removed.

Currently output mesh in the .frd format is not possible to open in the cgx.