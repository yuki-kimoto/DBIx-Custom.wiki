=head1 DBIx::connector

If you want to use DBIx::Custom in prefork enviromnet, you must use database connection manager such as L<DBIx::Connector>.

You can define the following class extending L<DBI> to use L<DBIx::Connector>.

     package MyDBI;
     
     use base 'DBIx::Custom';
     
     use DBIx::Connector;
     
     __PACKAGE__->attr(connection_manager => sub {
         my $self = shift;
         
         my $cm = DBIx::Connector->new(
             $self->data_source,
             $self->user,
             $self->password,
             {
                 %{$self->default_dbi_option},
                 %{$self->dbi_option}
             }
         );
         
         return $cm
     });
     
     sub dbh { shift->connection_manager->dbh }
     
     sub connect {
         my $self = shift->SUPER::new(@_);
         
         return $self;
     }
