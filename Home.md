YALL is a subsystems based logging library. It allow to handle multiple ways to log message from differents parts of an application thanks to subsystems creation.

Completely wrote in C, YALL allow to define `subsystems` which are subset of parameters used to display a log message. These subsystems can inherit from one another, redefine parents parameters and many other features !

Example : 

>       yall_init();
>
>       #ifdef DEBUG
>       yall_enable_debug();
>       #endif
>
>       yall_config_set_tab_width(4);
>       yall_config_set_std_header_template("[%d] :: %-9l : %f : \n\t");
>       yall_config_set_call_header_template("[%d] :: %-9l : %s : ");
>        
>       yall_set_subsystem("yall_cpp_test", NULL, yall_debug, yall_console_output, NULL);
>       yall_set_subsystem("io", "yall_cpp_test", yall_debug, yall_console_output, NULL);
>       yall_set_subsystem("memory", "yall_cpp_test", yall_debug, yall_console_output, NULL);
>
>       YALL_DEBUG("yall_cpp_test", "%s, %d", yall_get_version_string(), yall_get_version());
>       YALL_DEBUG("io", "IO subsystem ready.");
>       YALL_CALL_ERR("memory", memoryInfos, NULL);
>
>       yall_set_subsystem("scheduler", "yall_test_cpp", yall_debug, yall_console_output, NULL);
>
>       YALL_ALERT("scheduler" , "Using process 7034.");
>
>       yall_disable_subsystem("scheduler");
>       YALL_DEBUG("scheduler", "Starting process 52233.");
>       yall_enable_subsystem("scheduler");
>
>       yall_close_all();