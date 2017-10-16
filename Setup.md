# Initialization

Initializing the library is pretty simple, `yall_init()` must be called without any argument. If the function has already been called, `yall_init()` will only increment a `number of uses` counter and returns. This mechanism allow to use Yall inside a library and to ensure the logging system will be usable.

# Closing

Two flavours of the closing function exists : 
* `yall_close()` : which decrement the `number of uses` counter, if this counter equals to 0, all the library mechanism are freed. `YALL_NOT_INIT` will be returned if the library is not initialized.
* `yall_close_all()` : will call `yall_close()` until `YALL_NOT_INIT` is returned.

`yall_init()` must be called before each library use, nested libraries using Yall can each call `yall_init()` without any conflict to ensure the library is ready to be used. Once logging is done, `yall_close()` must be called, or `yall_close_all()` to ensure all instance of the library will be closed.