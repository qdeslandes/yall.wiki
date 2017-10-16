# Log levels

Log levels are based on BSD Syslog Protocol ([RFC 3164](https://www.ietf.org/rfc/rfc3164.txt)), they are stored as a `yall_log_level` type in an enumeration. The higher the value, the higher the criticality :

* `0` : ̀`yall_debug`
* `1` : ̀`yall_info`
* `2` : ̀`yall_notice`
* `3` : ̀`yall_warning`
* `4` : ̀`yall_err`
* `5` : ̀`yall_crit`
* `6` : ̀`yall_alert`
* `7` : ̀`yall_emerg`

# Macros

For each log level, a set of different macros are available : 

* `YALL_<log_level>(<subsystem>, <format>, ...)` : write a new log message with `<subsystem>` parameters, using the given `<format>` and the following arguments if any.
* `YALL_<log_level>_IF(<subsystem>, <expr>, <format>, ...)` : same as the previous one, except that the message will be logged only if `<expr>` is true.
* `YALL_CALL_<log_level>(<subsystem>, <function>, <args>)` : will call `<function>` to generate the log message, more information inside the [Call](Call) section.
* `YALL_CALL_<log_level>_IF(<subsystem>, <expr>, <function>, <args>)` : will call `<function>` to generate the log message only if `<expr>` is true, more information inside the [Call](Call) section.