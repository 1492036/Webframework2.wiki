@RequestMapping("/viewProduct/{productId}")
	public String viewProduct(@PathVariable int productId, Model model) {
		
		Product product = productService.getProductById(productId);
		model.addAttribute("product", product);
		
		return "viewProduct";
	}

이렇게 컨트롤러를 작성하였으며

tiles.xml에 

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE tiles-definitions PUBLIC
       "-//Apache Software Foundation//DTD Tiles Configuration 3.0//EN"
       "http://tiles.apache.org/dtds/tiles-config_3_0.dtd">
<tiles-definitions>

	<definition name="base" template="/WEB-INF/templates/layout.jsp">
		<put-attribute name="title" value="eStore homepage" />
		<put-attribute name="menu" value="/WEB-INF/templates/menu.jsp" />
		<put-attribute name="footer" value="/WEB-INF/templates/footer.jsp" />
	</definition>
	
	<!-- definition name의 값과 controller의 return 값이랑 일치해야한다. -->
	<definition name="home" extends="base">
		<put-attribute name="title" value="My eStore homepage" />
		<put-attribute name="body" value="/WEB-INF/views/home.jsp" />
	</definition>
	
	<definition name="products" extends="base">
		<put-attribute name="title" value="Products page" />
		<put-attribute name="body" value="/WEB-INF/views/products.jsp" />
	</definition>
	
	<definition name="admin" extends="base">
		<put-attribute name="title" value="Administrator page" />
		<put-attribute name="body" value="/WEB-INF/views/admin.jsp" />
	</definition>
	
	<definition name="productInventory" extends="base">
		<put-attribute name="title" value="ProductInventory page" />
		<put-attribute name="body" value="/WEB-INF/views/productInventory.jsp" />
	</definition>
	
	<definition name="addProduct" extends="base">
		<put-attribute name="title" value="Add Product page" />
		<put-attribute name="body" value="/WEB-INF/views/addProduct.jsp" />
	</definition>
	
	<definition name="updateProduct" extends="base">
		<put-attribute name="title" value="Update Product page" />
		<put-attribute name="body" value="/WEB-INF/views/updateProduct.jsp" />
	</definition>
	<definition name="login" extends="base">
		<put-attribute name="title" value="Login page" />
		<put-attribute name="body" value="/WEB-INF/views/login.jsp" />
	</definition>
	
	<definition name="viewProduct" extends="base">
	<put-attribute name="title" value="viewProduct page" />
		<put-attribute name="body" value="/WEB-INF/views/viewProduct.jsp" />
	</definition>
	
</tiles-definitions>

추가 함과 동시에.

viewProduct.jsp를 

<div class="container">
	<h2>Product Detail</h2>
	<p>디테일한 정보를 보여주는 화면입니다.</p>
<div class="row">
	<div class="col-md-6">
		<c:set var="imageFilename" value="/resources/image/${product.id}.jpg"/>
		<img src="<c:url value="${imageFilename}"/>" alt="image"
		style="width:80%"/>
		
		<div class = "col-md-6">
			<h3>${product.name}</h3>
			<p>${product.description}</p>
			<p>Manufacturer: ${product.manufacturer}</p>
			<p>Category: ${product.category}</p>
			<h3>${product.price}</h3>
		</div>
	</div>
</div>
</div>

이런식으로 작성하였습니다.


## 실행화면 입니다.

![](https://user-images.githubusercontent.com/38847676/55668867-7f017f80-58aa-11e9-8a2e-66e868c2e68e.jpg)

![](https://user-images.githubusercontent.com/38847676/55668869-87f25100-58aa-11e9-839f-227d3de0596b.jpg)