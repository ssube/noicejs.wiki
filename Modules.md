Modules allow you to group dependencies and test providers. Your modules must extend the `Module` base class and override the `configure` method with your bindings. A minimal module looks like:

    import {Module} from 'noice';

    class NetworkModule extends Module {
      configure() {
        this.bind(Server).to(NetworkServer);
      }
    }