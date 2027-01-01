# Everything but the program's own main, for the tests
service_sources = files(
    'Cli.vala',
    'Controller.vala',
    'Receiver.vala',
    'Captive.vala',
    'NetworkRules.vala',
)

executable(
    'org.orbylis.tailscale',
    'Application.vala',
    service_sources,
    dependencies: [glib_dep, gio_dep, gio_unix_dep, json_dep, meson.get_compiler('vala').find_library('posix')],
    install: true
)
