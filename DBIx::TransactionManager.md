=head1 DBIx::TransactionManager

DBIx::TransactionManager is transaction manager.
If you want to this module with DBIx::Custom, do the following using C<helper()>.

    use DBIx::TransactionManager;
    $dbi->helper(
        txn_scope => sub {
            my $self = shift;
            
            require DBIx::TransactionManager;
            
            $self->{_transaction_manager}
              ||= DBIx::TransactionManager->new($self->dbh);
            
            return $self->{_transaction_manager}->txn_scope;
        }
    );

or do the following using inheritance.

    package MyDBI;
    use base 'DBIx::Custom';
    
    use DBIx::TransactionManager;

    sub txn_scope {
        my $self = shift;
        
        require DBIx::TransactionManager;
        
        $self->{_transaction_manager}
          ||= DBIx::TransactionManager->new($self->dbh);
        
        return $self->{_transaction_manager}->txn_scope;
    }

