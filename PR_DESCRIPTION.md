# Concurrent Cell Execution via Message ID Tracking

## Summary

This PR implements concurrent cell execution by properly tracking Jupyter message IDs. Previously, running multiple cells quickly would cause outputs to appear in the wrong cells because Molten routed all messages to a single output buffer. Now, messages are correctly routed based on their `parent_header["msg_id"]`, enabling true concurrent execution.

## Problem

**Before this change:**
- Running multiple cells in quick succession caused output confusion
- The "restart and run all cells" workflow was slow (sequential execution)
- Users had to wait for each cell to complete before running the next
- Output from cell A could appear in cell B's output window

**Root cause:** Molten ignored the `msg_id` returned by `kernel_client.execute()` and routed ALL kernel messages to a single `current_output` buffer without filtering.

## Solution

Implement proper Jupyter protocol message routing:

1. **Track message IDs**: Store the `msg_id` returned by `kernel_client.execute()`
2. **Register executions**: Map each `msg_id` to its target `Output` buffer
3. **Route by msg_id**: In `runtime.tick()`, route messages to the correct output based on `parent_header["msg_id"]`
4. **Maintain compatibility**: Keep legacy single-output mode when `output` parameter is provided

## Changes

### Core Implementation

**`runtime.py`:**
- Added `active_executions: Dict[str, Output]` to track msg_id → Output mapping
- Modified `run_code()` to return `msg_id` from `kernel_client.execute()`
- Added `register_execution(msg_id, output)` method for concurrent tracking
- Enhanced `tick()` to route messages by `parent_header["msg_id"]`
- Cleanup completed executions when status reaches "idle"

**`moltenbuffer.py`:**
- Added `execution_msg_ids: Dict[CodeCell, str]` to track executing cells
- Updated `tick()` to enable concurrent execution mode (passes `output=None` to runtime)
- Clear non-selected floating windows to prevent stacking
- Proper cleanup when cells complete

**`outputbuffer.py`:**
- Fixed virtual output update logic to allow running cells to update status

### Documentation

Added comprehensive `CONCURRENT_EXECUTION_IMPLEMENTATION.md` explaining:
- Problem statement and solution approach
- Detailed code changes with before/after examples
- Jupyter protocol message flow diagrams
- Testing methodology
- Edge cases and compatibility notes

## Benefits

✅ **Faster workflow**: "Restart and run all" executes cells concurrently instead of sequentially
✅ **Better UX**: No more waiting for slow cells before running quick ones
✅ **Correct output**: Messages always appear in the right cell
✅ **Backwards compatible**: Legacy single-output mode still works when needed
✅ **Proper cleanup**: Completed executions are removed from tracking

## Testing

Tested extensively with:
- ✅ Single cell execution (backwards compatibility)
- ✅ Multiple cells run sequentially
- ✅ Multiple cells run concurrently (Shift+Enter through multiple cells)
- ✅ "Restart and run all cells" workflow
- ✅ Long-running cells mixed with quick cells
- ✅ Error outputs routing to correct cells
- ✅ Image/rich output display in correct cells

**Test environment:**
- Neovim 0.11.4
- Python 3.12 (miniforge3)
- IPython 8.x
- Jupyter kernel protocol 5.3

## Edge Cases Handled

1. **Execution cleanup**: Completed executions removed when kernel reaches "idle" status
2. **Window management**: Non-selected floating windows cleared to prevent stacking
3. **Status updates**: Running cells can update their status display properly
4. **Legacy mode**: When `output` is provided to `tick()`, uses single-output routing

## Migration Path

**No breaking changes!** This is purely additive:
- Existing code continues to work unchanged
- New concurrent mode automatically activates when using Molten's built-in cell execution commands
- Users can opt to use legacy mode by calling runtime methods directly

## Documentation

The `CONCURRENT_EXECUTION_IMPLEMENTATION.md` file provides:
- Architecture overview
- Implementation details
- Code examples
- Message flow diagrams
- Testing guidance

## Future Enhancements

Potential follow-ups (not in this PR):
- Add configurable concurrency limits (e.g., max 5 cells executing simultaneously)
- Cell execution queue/prioritization
- Visual indicators for which cells are currently executing
- Execution timeout handling

## Checklist

- [x] Implementation follows Jupyter protocol correctly
- [x] Backwards compatible with existing workflows
- [x] Comprehensive documentation included
- [x] Tested in real-world usage (Molten + IPython + data analysis notebooks)
- [x] No breaking changes to API
- [x] Proper cleanup of resources

---

**Related issues:** N/A (proactive enhancement)

**Screenshots/Demo:** Can provide video demonstration if helpful showing before/after behavior with "restart and run all cells" workflow.
