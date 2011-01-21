=head1 MySQL Examples

=head2 limit clause

Limit clause has different format every database system. 
It is good to use same format as the following way.
    
    # {limit COUNT OFFSET}
    select * from book {limit 1 0};

    # Expanded to the following SQL
    select * from book limit 0, 1;

Register tag processor to use above limit clause.

    $dbi->register_tag_processor(
        limit => sub {
            my ($count, $offset) = @_;
            
            my $s = '';
            $offset = 0 unless defined $offset;
            $s .= "limit $offset";
            $s .= ", $count";
            
            return [$s, []];
        }
    );
