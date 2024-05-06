### Route Params
1. Display details page based on the id. In the Route we give **:id** for the ids. We can also add multiple parameters like /:id/:type


          <BrowserRouter>
          <Header />
                <Routes>
                    <Route path="/" element={<Home/>}/>
                    <Route path="/about" element={<About/>}/>
                    <Route path="/vans" element={<Vans/>}/>
                    <Route path="/vans/:id" element={<VanDetail/>} />
                </Routes>
                 <Footer/>
            </BrowserRouter>

2. In the parent page - we use **Link to** open details page with the given id on click
Add aria-label to the link elements so that the screen reader reads the link will take to a new page 

        <Link to={van.id} aria-label={`View details for ${van.name}, 
                             priced at $${van.price} per day`}>
            <img src={van.imageUrl} />
            <div className="van-info">
                <h3>{van.name}</h3>
                <p>${van.price}<span>/day</span></p>
            </div>
            <i className={`van-type ${van.type} selected`}>{van.type}</i>
                </Link>

3. In the details page - we'll use **useParams()** hook to get the id and use it 


          const params = useParams(); 

make an api call and pass the params in the request url 

 
     const params = useParams();
    const url = `/api/vans/${params.id}`
     const dependency = params.id;
    const [van] = useFetch(url, dependency)


    