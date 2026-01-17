# PASSWORD-CHECK
checks the length of the password, provides error.

Private Sub btnLogin_Click(sender As Object, e As EventArgs) Handles btnLogin.Click
If txtPassword.Text.Length &lt;&gt; 6
Then
Err.SetError(txtPassword, &quot;Password must be 6 characters long.&quot;)
Else
Err.SetError(txtPassword, &quot;&quot;)
End If
End Sub
