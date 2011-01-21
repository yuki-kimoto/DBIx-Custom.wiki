=head1 Tag Examples

=head2 Register tag processor

Register tag processor to use C<register_tag_processor()>.

    $dbi->register_tag_processor(
        limit => sub {
            # ...
            return [$sql, $columns];
        }
    );

Use tag.

    select * from book {limit 3 0};

=head2 limit clause

Limit clause has different format every database system. 
It is good to use same format as the following way.
    
    # {limit COUNT OFFSET}
    select * from book {limit 3 0};

SQLite
        limit => sub {
            my ($count, $offset) = @_;
            
            my $s = '';
            $s .= "limit $count";
            $s .= " offset $offset" if defined $offset;
            
            return [$s, []];
        },

This is expanded to the follwowing SQL.

    select * from book limit 3 offset 0

MySQL
        limit => sub {
            my ($count, $offset) = @_;
            
            my $s = '';
            $offset = 0 unless defined $offset;
            $s .= "limit $offset";
            $s .= ", $count";
            
            return [$s, []];
        }

This is expanded to the follwowing SQL.

    select * from book {limit 0 3};
