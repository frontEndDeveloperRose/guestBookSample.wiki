package guestBookControllers;

import java.io.IOException;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.List;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import guestBookModel.GuestBookEntry;

@WebServlet("/DeleteComment")
public class DeleteComment extends HttpServlet {

    private static final long serialVersionUID = 1L;

    public DeleteComment()
    {
        super();
    }
    @SuppressWarnings("unchecked")
	private GuestBookEntry getEntry( Integer id ) throws ServletException
    {
        GuestBookEntry entry = null;
        Connection c = null;
        try
        {
        	String url = "jdbc:mysql://localhost/us123abc29";
            
        	String username = "us123abc29";
            
        	String password = "abcd";

            String sql = "select * from guestbook where id = ?";

            c = DriverManager.getConnection( url, username, password );
            
            PreparedStatement pstmt = c.prepareStatement( sql );
            
            pstmt.setInt( 1, id );
            
            ResultSet rs = pstmt.executeQuery();

            //Integer id = Integer.valueOf( request.getParameter( "id" ) );
            @SuppressWarnings("unchecked")
			List<GuestBookEntry> entries = (List<GuestBookEntry>) getServletContext().getAttribute(
                "entries" );
            for( GuestBookEntry entry1 : entries )
            
            if( rs.next() )
               if(   entry1.getId() == id) {
                	
                	((List<GuestBookEntry>) entry1).remove(entry1);
                	
                	break;
                	
                }
                    
        }
        catch( SQLException e )
        {
            throw new ServletException( e );
        }
        finally
        {
            try
            {
                if( c != null ) c.close();
            }
            catch( SQLException e )
            {
                throw new ServletException( e );
            }
        }

        return entry;
    }
    @SuppressWarnings("unchecked")
    protected void doGet( HttpServletRequest request,
            HttpServletResponse response ) throws ServletException, IOException
        {
            // get the entry to be edited
            Integer id = Integer.valueOf( request.getParameter( "id" ) );
            
            GuestBookEntry entry = getEntry( id );

            // pass the entry to jsp using request scope
            request.setAttribute( "entry", entry );
            
            
            request.getRequestDispatcher( "/WEB-INF/DeleteComment.jsp" ).forward(
                request, response );
        }


    protected void doPost( HttpServletRequest request,
        HttpServletResponse response ) throws ServletException, IOException
    {
        // get the entry to be edited
        Integer id = Integer.valueOf( request.getParameter( "id" ) );
        
        String name = request.getParameter( "name" );
        
        String message = request.getParameter( "message" );

        Connection c = null;
        try
        {
String url = "jdbc:mysql://localhost/us123abc29";
            
        	String username = "us123abc29";
            
        	String password = "abcd";

            String sql = "delete from guestbook (id, name, message) values (?, ?, ?)";

            c = DriverManager.getConnection( url, username, password );
            
            PreparedStatement pstmt = c.prepareStatement( sql );
            
            
     
            pstmt.setString( 1, name );
            
            pstmt.setString( 2, message );
            
            pstmt.setInt( 3, id );
            
            pstmt.executeUpdate();
        }
        catch( SQLException e )
        {
            throw new ServletException( e );
        }
        finally
        {
            try
            {
                if( c != null ) c.close();
            }
            catch( SQLException e )
            {
                throw new ServletException( e );
            }
        }

        // send the user back to the guest book page
        response.sendRedirect( "GuestBook" );
    }

}