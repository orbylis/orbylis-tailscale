dbus_service_config = configuration_data()
dbus_service_config.set('bindir', bindir)
configure_file(
    input: 'org.orbylis.tailscale.service.in',
    output: 'org.orbylis.tailscale.service',
    configuration: dbus_service_config,
    install_dir: get_option('datadir') / 'dbus-1' / 'services'
)
