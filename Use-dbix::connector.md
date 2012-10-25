=head1 Use DBIx::Connector

[[DBIx::Custom Documents]] >

When you want to run web application in production environment, you will need database connection management. If database conection remain for a long time, the connection will be dropped automatically by RDBMS. If you use prefork web server or mod_perl, connection will be dropeed unexpectedly.

Let's use connection manager. L<DBIx::Connector>, which is one of connection managers, fix database connection automatically. When you use L<DBIx::Connector> with L<DBIx::Connector>, you set C<connector> attribute to C<1>.

  my $dbi = DBIx::Custom->connect(
    dsn => "dbi:mysql:database=$database",
    user => $user,
    password => $password,
    dbi_option => {mysql_enable_utf8 => 1},
    connector => 1
  );

You can get L<DBIx::Connector> by C<connector> attribute.

  my $connector = $dbi->connector;

Execute one transaction.

  $dbi->connector->txn(sub {
    # Process1
    ...

    # Process2
    ...
  });

See also L<DBIx::Connector> document.

=head2 Use other connection manager

You can use other connection manager. Connection manager must have C<dbh> method.

  my $connector = DBIx::SomeConnector->new(
    "dbi:mysql:database=$database",
    $user,
    $password,
    {
        %{DBIx::Custom->new->default_dbi_option},
        mysql_enable_utf8 => 1
    }
  );

  my $dbi = DBIx::Custom->connect(connector => $connector);

You can set C<connector> attribute to connection manager. Set L<DBI> option to L<DBIx::Custom> default options(which is get by C<default_dbi_option> method) and your options.
