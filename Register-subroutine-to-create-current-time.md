=head1 Register subroutine to create current time

[[DBIx::Custom Documents]] >

Register subroutine to create time by C<new> attribute.

  $dbi->now(
    sub {
      my ($sec, $min, $hour, $mday, $mon, $year) = localtime;
      $mon++;
      $year += 1900;
      return sprintf("%04d/%02d/%02d %02d:%02d:%02d");
    }
  );

By default, this subroutine return the time which has the format like C<2011-10-14 05:05:27> 

This current time is used by C<insert> method's C<created_at> option and C<update> method's C<updated_at> option and C<updated_at> option.

You can use database function using scalar reference.

  $dbi->now(\"now()");
