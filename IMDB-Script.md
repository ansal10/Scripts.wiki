	class IMDBParser

	  attr_accessor :page ,:generes, :filename, :error_filename
	  FORMAT = {
	      title: '',
	      rating: '',
	      generes: [],
	      imdb_id: '',
	      year: '',
	      type: '',  #series or movie
	      plot: ''
	  }.freeze
	  def initialize
	    self.generes = 'Horror'
	    self.filename = "/Users/ansal/Downloads/imdb/#{generes}.json"
	    self.error_filename = "/Users/ansal/Downloads/imdb/#{generes}_errors.json"
	    self.page = JSON.parse(IO.read(filename).split("\n")[-1])['page'].to_i-1 rescue 0
	  end

	  def fetch
	    items_count = 0
	    while page >= 0 do
	      start_time=Time.now
	      self.page = page + 1
	      html = HTTParty.get(url).body
	      fetched_time = Time.now
	      puts "Fetching tooks #{fetched_time-start_time} seconds"
	      doc = Nokogiri::HTML(html)
	      File.open(filename, 'a+') do |file|
	        items_count = 0
	        parse(doc) do |item|
	          if item.present?
	            file.puts(item.to_json)
	            items_count += 1 if item.present?
	          end
	        end
	      end
	      end_time = Time.now
	      puts "Parsing tooks #{end_time-fetched_time} seconds"
	      puts "Completed Page number #{self.page} with items count = #{items_count}\n"
	      sleep(2)
	      break if items_count == 0
	    end
	  end

	  def parse(doc)
	    html_items = doc.css("[class='lister-item mode-advanced']")
	    html_items.each do |item|
	      yield mapped_item(item)
	    end
	  end

	  def mapped_item(item)
	    title = nil
	    begin
	      title = item.css('h3').css("a")[0].text.strip
	      generes = item.css('p').css("[class='genre']").text.strip.split(",").map{|x| x.strip}
	      imdb_id = item.css('h3').css("a")[0]['href'].split("/")[2].strip
	      imdb_link = "http://www.imdb.com#{item.css('h3').css("a")[0]['href']}"
	      years = item.css("[class='lister-item-year text-muted unbold']")[0].text.tr('() ','')
	      years = years.split('–').map{ |x| x.strip }.compact
	      year = years[0].to_i
	      plot = item.css("p")[1].text.strip
	      rating = item.css("[class = 'inline-block ratings-imdb-rating']").text.strip.to_f
	      votes = item.css("[class='sort-num_votes-visible']").css("[name='nv']").text.strip.to_i
	      runtime = item.css("p")[0].css("[class='runtime']").text.split(" ")[0].to_i
	      image_link = item.css("[class='lister-item-image float-left']").css("[class='loadlate']").attr('src').text rescue nil
	      if years.size > 1 or runtime <= 60
	        type = :series
	      else
	        type = :movie
	      end
	      data = {
	          title: title,
	          generes: generes,
	          imdb_id: imdb_id,
	          year: year,
	          start_year: year,
	          end_year: years[1].present? ? years[1].to_i : nil,
	          plot: plot,
	          rating: rating,
	          votes: votes,
	          type: type,
	          image_link: image_link,
	          runtime: runtime,
	          imdb_link: imdb_link,
	          page: page
	      }.with_indifferent_access
	      return data
	    rescue StandardError =>ex
	      File.open(error_filename, 'a+') do |file|
	        file.puts "Error Parsing id=#{title} with raw_data={{#{item.to_s}}} with Exception message=#{ex.message} and traceback={{#{ex.backtrace.to_s}}}"
	      end
	      return nil
	    end

	    end

	  def url
	    return "http://www.imdb.com/search/title?genres=#{generes}&explore=genres&page=#{page}&sort=user_rating,desc&ref_=adv_nxt"
	  end
	end