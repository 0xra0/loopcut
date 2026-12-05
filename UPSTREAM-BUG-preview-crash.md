# Draft upstream bug report — crash in `bpy.ops.ed.lib_id_generate_preview()`

Status: happened once, not reproduced in 4 attempted reproductions. Filed here so the evidence is
ready if it recurs. Do not submit to upstream until it reproduces.

---

**System:** Linux, X11 (also Wayland session), AMD GPU via HIP, Blender 5.2.2 LTS
(commit `fcd6c520b8d`, local build 2026-12-05, Clang 23.1, CMake 4.5.1).

**Broken:** hard crash (SIGABRT, `pthread_once`) while `bpy.ops.ed.lib_id_generate_preview()` runs.

**Work:** an earlier 5.2 build of the same tree did not crash on this operator; the crash appeared
in a freshly built binary and did not survive a restart of the same task.

**Short description:** generating a data-block preview from a Python timer can abort inside the
preview/`pthread_once` path when the call is interleaved with other main-thread work.

**Exact steps for others to reproduce the issue (so far NOT reproducing):**

1. Open Blender with GUI.
2. Run the following from a Python timer (so each step is a separate main-loop tick, letting the
   asynchronous preview jobs of the previous tick interleave with the next one):

```python
import bpy

state = {"i": 0}

def step():
    i = state["i"]
    bpy.ops.mesh.primitive_plane_add(size=10)
    bpy.ops.mesh.primitive_ico_sphere_add(subdivisions=1, radius=0.05, location=(0, i * 0.5, 3))
    obj = bpy.context.active_object
    with bpy.context.temp_override(selected_ids=[obj], selected_editable_objects=[obj],
                                   active_object=obj):
        bpy.ops.ed.lib_id_generate_preview()
    state["i"] += 1
    if state["i"] < 10:
        return 0.5
    bpy.ops.wm.quit_blender()
    return None

bpy.app.timers.register(step, first_interval=1.0)
```

**What happened once (the original crash):**

Context: an autonomous agent (Loopcut add-on) executed model-written code through a main-thread
timer pump. The session's log also showed these environment conditions in the same Blender launch:

- `Exception in module register(): /usr/share/blender/5.2/scripts/addons_core/bl_pkg/__init__.py`
  caused by `ModuleNotFoundError: No module named 'cattrs'` (bundled `bl_pkg` add-on failed to
  import `_bpy_internal.http.downloader`)
- `cycles | WARNING CUEW initialization failed: Error opening the library`
- `Loopcut: shader compilation set to Subprocess (Preferences > System); it applies after a restart.`

The operator sequence before the crash (from `blender.crash.txt`):

```
bpy.ops.mesh.primitive_plane_add(size=10, ...)
bpy.ops.mesh.primitive_ico_sphere_add(subdivisions=1, radius=0.05, ...)
bpy.ops.ed.lib_id_generate_preview()  # Operator
```

Crash backtrace (relevant frames):

```
blender(+0x1dde958)
libc pthread_once(+0x99fc6)
blender(+0x1dde73a)
...
# Python backtrace
  File "<loopcut>", line 8 in <module>
  File ".../loopcut/tools.py", line 637 in run_python
  File ".../loopcut/tools.py", line 1549 in execute
  File ".../loopcut/agent.py", line 384 in call
  File ".../loopcut/agent.py", line 357 in guarded
  File ".../loopcut/mainthread.py", line 94 in _pump
```

`tools.py:637` is the `exec()` of model-written code on the main thread; the abort is inside
native preview-render code, under `pthread_once` (suggests a one-time-init race, e.g. GPU context
or icon-render job setup colliding with other main-thread work in the same tick window).

**Tried reproductions, all survived:**

| # | Setup | Result |
|---|---|---|
| 1 | Background mode, straight loop ×5 | poll rejects (`G.background`) — no crash |
| 2 | GUI, straight loop ×5, no context override | `RuntimeError: poll() No data-block selected or active` |
| 3 | GUI, `temp_override(selected_ids, active_object)`, ×3 in one tick | 3× FINISHED |
| 4 | GUI, same override, 10 iterations across timer ticks (0.5 s apart) | 10× FINISHED |

**Notes for the report if it reproduces:**

- The `bl_pkg`/`cattrs` import failure and the CUEW warning may be relevant — the crash session had
  a partially broken add-on environment; both were absent in the clean retries.
- Ask whether `icon_render_id`/`ED_preview_kill_jobs` is safe to call from a timer tick while
  previous preview jobs are still queued.
