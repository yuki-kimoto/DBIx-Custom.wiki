=head1 Fetch row

[[DBIx::Custom Documents]] >

Return value of C<execute> method or C<select> method is L<DBIx::Custom::Result> object.
L<DBIx::Custom::Result> have many ways to fetch rows.

=head2 C<fetch> - each row as array

Fetch a row and put it into array reference.

  my $row = $result->fetch;

You get the following data.

  ['Perl', 'Ken']

Generally, C<fetch> method is used with while loop.
If there is no row to fetch, C<fetch> method return C<undef>.

  while (my $row = $result->fetch) {
    my $title  = $row->[0];
    my $author = $row->[1];
  }

=head2 C<fetch_one> - only one row as array

Fetch only one row and put it into array reference.
Automatically, Statement handle is finished
by C<finish> method of L<DBI>'s statement handle
after one row is fetched.

  my $row = $result->fetch_one;

You get the following data.

  ['Perl', 'Ken']

=head2 C<fetch_all> - fetch all rows

Fetch all rows and put it into array of array reference.

  my $rows = $result->fetch_all;

You can get the following data.

  [
    ['Perl', 'Ken'],
    ['Ruby', 'Mike']
  ]

=head2 C<fetch_hash> - fetch each row as hash

Fetch a row and put it into hash refernece.

  my $row = $result->fetch_hash;

You get the following data.

  {title => 'Perl', author => 'Ken'}

Generally, C<fetch_hash> method is used with while loop.
If there is no row to fetch, C<fetch_hash> method return C<undef>.

  while (my $row = $result->fetch_hash) {
    my $title  = $row->{title};
    my $author = $row->{author};
  }

=head2 C<fetch_hash_one> or C<one> - fetch only one row

Fetch only one row and put it into hash reference.
Automatically, Statement handle is finished
by C<finish> method of L<DBI>'s statement handle
after one row is fetched.

  my $row = $result->fetch_hash_one;

You get the following data.

  {title => 'Perl', author => 'Ken'}

C<one> is alias for C<fetch_hash_one> to write it shorter.

  my $row = $result->one;

=head2 C<fetch_hash_all> or C<all> - fetch all rows as hash

Fetch all rows and put it into array of hash reference.

  my $rows = $result->fetch_hash_all;

You get the following data.

  [
    {title => 'Perl', author => 'Ken'},
    {title => 'Ruby', author => 'Mike'}
  ]

C<all> is alias for C<fetch_hash_all> to write it shorter.

  my $rows = $result->all;
