=head2 The way to embed value to Null allowed column

You must enable NOT NULL constraint to every column if you can create table by yourself.
But if you can't create table, there maybe null allowed column.

You don't compare null value by C<=> operator
because the following compare is false 

    NULL = NULL   ->   false

You must use "IS NULL" about null value.

So you must write the following clause. it contains two placeholder 

    WHERE (title = ? OR (? IS NULL AND title IS NULL))

In DBIx::Custom, do this.
    
    my $param = {title => undef};
    my $p = {title => [($param->{title}) x 2]};
    my $sql = "SELECT from book WHERE (title = ? OR (? IS NULL AND title IS NULL))"
    $dbi->execute($sql, param => $p);
