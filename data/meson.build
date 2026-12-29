systemd_user_unit_dir = get_option('systemduserunitdir')
if systemd_user_unit_dir != 'no'
    systemd_dep = dependency('systemd')

    if systemd_user_unit_dir == ''
        systemd_user_unit_dir = systemd_dep.get_variable('systemduserunitdir', pkgconfig_define: ['prefix', prefix])
    endif

    service_config = configuration_data()
    service_config.set('bindir', bindir)

    configure_file(
        input: 'org.orbylis.tailscale.service.in',
        output: 'org.orbylis.tailscale.service',
        configuration: service_config,
        install_dir: systemd_user_unit_dir
    )
endif

install_data(
    'org.orbylis.tailscale.desktop',
    install_dir: get_option('datadir') / 'applications'
)

install_data(
    'org.orbylis.tailscale.gschema.xml',
    install_dir: get_option('datadir') / 'glib-2.0' / 'schemas'
)

# In its own directory: the D-Bus service file has the same file name as the systemd unit, and two configure_file()
# calls in one directory write the same build file, so one silently replaces the other.
subdir('dbus')

# The Tailscale mark in elementary style, used by Settings, onboarding, the panel and Quick Settings
install_data(
    'icons' / 'org.orbylis.tailscale.svg',
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'scalable' / 'apps'
)

install_data(
    'icons' / 'org.orbylis.tailscale-symbolic.svg',
    'icons' / 'org.orbylis.tailscale-disconnected-symbolic.svg',
    'icons' / 'org.orbylis.tailscale-exit-node-symbolic.svg',
    'icons' / 'org.orbylis.tailscale-paused-symbolic.svg',
    install_dir: get_option('datadir') / 'icons' / 'hicolor' / 'symbolic' / 'apps'
)
