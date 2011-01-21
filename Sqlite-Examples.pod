=head1 Sqlite-Examples

=head2 limit clause

h3. Limit clause
    
    # {limit COUNT OFFSET}
    select * from book {limit 1 0};

SQLite

    $dbi->register_tag_processor(
        limit => sub {
            my ($count, $offset) = @_;
            
            my $s = '';
            $s .= "limit $count";
            $s .= " offset $offset" if defined $offset;
            
            return [$s, []];
        }
    );